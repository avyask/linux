.. SPDX-License-Identifier: GPL-2.0

===========================================
Experimental KSM relocation (Linux 7.0 only)
===========================================

This patch builds on the singleton fakeDD patch. It is an experimental,
boot-only placement policy for x86-64 with 4-KiB pages and CONFIG_CONTIG_ALLOC.
It is not a production memory-placement policy or a proven side-channel defense.

Enable and inspect
==================

Add these arguments when manually booting the patched kernel::

    ksm.relocate=1 ksm.relocate_nid=0

The default is disabled. The selected node must be online. Configuration
failure prevents KSM initialization and prints an error; it does not fall back
to ordinary KSM. No kernel installation or bootloader update is performed by
this patch. As usual, KSM requires mergeable VMAs and ``run=1`` to scan.

Read ``/sys/kernel/mm/ksm/relocation_stats`` to confirm enablement, node,
domain size and key readiness. ``key_ready`` becomes one on the first scan,
after the kernel RNG is ready. The 128-bit SipHash key is never exported.

Relocation mode forces fakeDD on, rejects disabling it, and rejects enabling
``use_zero_pages``. It bypasses smart-scan skipping so deferred candidates are
retried each full scan. It only admits order-0 candidates on the selected node.
Use ordinary anonymous host backing for QEMU RAM and disable THP on that
backing; a guest-only MADV_NOHUGEPAGE does not control the host backing.

Destination domain
==================

At KSM initialization, System RAM ranges are walked and filtered to online,
non-reserved, non-offline, non-poisoned frames in NORMAL or MOVABLE zones on the
selected node. CMA pageblocks are excluded. The remaining runs are recorded as
PFN intervals with cumulative indices. This is a fixed *permitted* domain, not
a list of currently free frames. Occupied frames may remain unavailable.

SipHash-2-4 hashes all PAGE_SIZE bytes with a boot-lifetime key. The upper half
of the 128-bit product ``hash * domain_size`` selects an index. The corresponding
interval translates it to a real PFN. For exactly 2^23 frames this selects 23
bits. A machine with 32 GiB may have fewer permitted frames and physical holes
may require more than 23 bits to represent its actual PFNs.

Memory offlining is rejected for the lifetime of this boot mode. Added memory
does not join the frozen domain. No occupancy-based rehash or random fallback
is used. Permanent destination conflicts can prevent admission indefinitely.

Admission and replacement
=========================

The sampled unchanged-checksum gate remains. It is a heuristic for unchanged
content, not a detector of same-value stores or a security hash.

An existing stable match is merged using ordinary KSM. Every stable destination
in this boot mode was admitted under the same placement policy. If the sharing
limit prevents reuse of the destination, admission is deferred: this mode does
not create another canonical copy elsewhere.

For an unmatched candidate, ksmd computes the target PFN. If it already equals
the source PFN, normal singleton promotion rechecks the target after write
protection; swapcache sources are rejected in this in-place path.

Otherwise ksmd calls::

    alloc_contig_range(target, target + 1, ACR_FLAGS_NONE,
                       GFP_KERNEL | __GFP_NOWARN)

No source folio or mmap lock is held across allocation. The allocator owns
pageblock isolation, PCP draining, occupant migration and buddy extraction.
Its success supplies one reference to an allocated order-0 destination.
Its failures defer admission. This synchronous call has no hard wall-clock
bound: the orchestrator's five-minute setup timeout is not a kernel deadline.

After acquisition, the destination is charged to the candidate mm's memory
cgroup. The candidate VMA is revalidated under mmap_read_lock, and the source
folio is trylocked. KSM's write_protect_page() removes writable/exclusive access,
checks references/pins, and performs the existing MMU notifier/TLB protocol.
The content-selected PFN is recomputed while the source is protected and locked.
If it differs from the allocated PFN, the attempt aborts.

The source is then copied to the destination. The destination becomes an
uptodate, dirty, swap-backed PageKsm. A stable node is allocated before publishing
any mapping. replace_page() checks that the source PTE still matches the protected
PTE, then replaces it with a read-only mapping of identical content. It supplies
the destination's mapping reference and removes the old mapping reference.
The rmap item, anon_vma reference and LRU membership are established while the
destination remains locked. Finally the allocation reference is dropped.

This is relocation by KSM copy-and-replacement, not migrate_pages() of the source.
It deliberately reuses the existing KSM PTE and rmap protocol. The source scanner
reference and folio lock prevent in-place write reuse; concurrent writers may
CoW instead, and the PTE identity check aborts a stale replacement. A content
hash is never used as an equality test when merging distinct pages.

Before publication, failure releases the destination/charge and any newly
inserted empty stable node. The original mapping/content remains valid, though
an attempted protection can leave it read-only, as with failed ordinary KSM
merges. Such a page is not admitted or marked PageKsm by the replacement path.

The relocation path bypasses the unstable tree and try_to_merge_two_pages().
This is intentional for the combined relocation+fakeDD experiment: a relocated
unique page is immediately represented as a singleton stable page. The
relocation-disabled ordinary KSM and fakeDD paths retain their previous behavior.

Preserving placement
====================

Generic migration and device migration reject PageKsm sources in this mode.
THP collapse also rejects them, including singleton pages. Swap allocation for
PageKsm folios is rejected. In-place promotion will not admit an existing
swapcache folio. Newly copied destinations have no swap backing allocated.
Consequently compaction/contiguous allocation cannot evict a canonical page to
make room for another canonical page with a colliding destination.

The preliminary PageKsm destination check only classifies a likely conflict;
correctness relies on the locked migration/swap/collapse guards, not that racy
observation. An unmapped page can still disappear normally, allowing a later
attempt to acquire its former frame.

CoW, unmapping, process exit and explicit unmerging are allowed. A CoW copy is
ordinary anonymous memory; on a subsequent scan it must satisfy admission again.
A unique page's former destination may be reused by unrelated allocations before
it returns. A victim-held destination stays occupied and can accept matching
merges. The resulting availability/latency difference is part of the experiment,
not a claim that these cases are indistinguishable.

These restrictions reduce reclaim flexibility and can cause memory pressure or
allocation failures. Use a controlled host with headroom. Hardware failures,
explicit unmapping/unmerging, writes and read pins that force unsharing are not
promised to preserve a mapping's PFN. Monitor mappings during experiments.

Observability
=============

``relocation_stats`` provides a snapshot serialized with ksmd. Attempts count
unmatched placement attempts; success counts copied replacements, and
already_placed counts successful in-place promotions. Merged counts successful
stable-match operations, including KSM bookkeeping cases; it is not an exact
count of physical copies avoided. Allocation failure counters distinguish
EBUSY, ENOMEM and other errors. Collision means the preliminary destination
check observed PageKsm; sharing-limit saturation may also appear here.
Changed, charge_failed, mapping_failed and unsupported explain other deferrals.
The latter counts scan observations, not distinct pages. alloc_ns and
alloc_max_ns record total and maximum acquisition duration. Counters do not reset
when run is stopped. Reading the snapshot can wait behind an allocation attempt.

The tracepoint ``ksm:ksm_relocate`` contains an opaque mm identifier, host virtual
address, old PFN, target PFN and result: 0 replaced, 1 already placed, 2 stable
merge, negative errno deferred. Root can correlate address/PFN with QEMU backing
mappings. Existing KSM tracepoints remain available. This is privileged
diagnostic data; do not feed target PFNs or outcomes to the attacker.
An event is historical: check the current mapping before declaring pool setup
complete. A successful placement can already have been invalidated by a write.

Validation required after boot
==============================

Run the companion userspace smoke test from the patch bundle. It checks two
singleton admissions, singleton CoW and return to the same PFN, duplicate merging,
five CoW/return cycles with an unchanged anchor, and content integrity during
concurrent scanning/writing. It restores scan knobs and leaves run stopped.
A timeout is reported with counters, rather than silently selecting different
contents for a blocked target. Initial candidate selection and counts are logged.

Also exercise a bounded memcg, mapping exit/unmerge, memory pressure, forced
migration, attempted THP collapse, and kernel fault injection for allocation
failures. Look for refcount, rmap, memcg, LRU, lockdep and page-allocation warnings.
Build success does not establish runtime correctness. Boot/runtime testing is
performed by the operator, not by the patch-generation workflow.

Design references (the v7.0 source tree)
=======================================

* Documentation/mm/ksm.rst: stable-tree ownership and reverse mapping.
* Documentation/admin-guide/mm/ksm.rst: controls, CoW, sharing limits and swap.
* Documentation/mm/page_migration.rst: folio locking, isolation and references.
* Documentation/mm/mmu_notifier.rst: replacing protected mappings with equal data.
* Documentation/security/siphash.rst: key generation and SipHash-2-4.
* mm/page_alloc.c: alloc_contig_range() and its v7.0 acr_flags_t interface.
