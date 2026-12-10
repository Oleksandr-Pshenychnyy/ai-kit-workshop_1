# Promotion activities and carry-over

The `EmployeeActivities` slice owns `EmployeeActivityEntity`. The `Promotions` slice writes activities only through
`IPromotionActivities` (`Shared/EmployeeActivities/`), implemented by `PromotionActivitiesService`.

## `CarriedFromPromotionId` means two different things

It is set by two writers in `PromotionActivitiesService`, and the code comments only describe the first:

- **Carry-over clone.** `AddCarryOverAsync` (called from `PromotionCreation`) copies surplus points onto the next
  promotion as a new row, always `Approved`.
- **Adopted pending activity.** `AdoptOrphanedAsync` (also called from `PromotionCreation`) moves an employee's
  `SelfReported` activity from a promotion that is no longer `InProgress` or `Ready` to the new one and sets the flag
  to the old promotion's id, so it shows under "carried" on the promotion page (`PromotionMapper` maps
  `IsCarriedOver` from the flag). It also adopts, **without** the flag, `SelfReported` activities with no promotion
  and `Approved` activities with no promotion and no flag (approved before any promotion existed).

What follows:

- Reads that filter `CarriedFromPromotionId == null` also hide adopted activities: `EmployeeActivitiesService.GetAll`
  (the employee's own list), its duplicate lookup, and the rule checks in `EmployeeActivityData`.
- To exclude clones only, check the status as well: clones are always `Approved`, never `SelfReported` or `Planned`.
- Don't block write paths on the flag alone; that blocks adopted activities by mistake.
- If a write turns an adopted activity back into an editable one, clear the flag.

Found on 2026-10-16: an agent that followed the "exclude carry-over clones" comments refused to reject an adopted
activity; the one that cleared the flag was right.

## Open issues (ask the PO before changing)

- `RevertApprovalAsync` refuses any row with the flag set (`CarriedOverNotRevertible`). An adopted activity that was
  approved later can't be reverted, against the rule above.
- There is no endpoint that deletes a promotion. The leaver cleanup in `PromotionsService` soft-deletes leavers' open
  promotions, and `DeleteAllForPromotionsAsync` deletes every activity whose `PromotionId` is one of them, adopted
  ones included, in one transaction.
- If a promotion row is ever hard-deleted, the FK sets `CarriedFromPromotionId` to null (`OnDelete(SetNull)`), which
  turns clones into look-alike standalone `Approved` rows. `AdoptOrphanedAsync` guards against reviving them only
  while the flag is still set.
