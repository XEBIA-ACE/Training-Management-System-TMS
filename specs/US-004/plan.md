# Implementation Plan: US-004

## Technical Context
- unresolved reference (artifact-SVC-005-api_spec)
- unresolved reference (artifact-SVC-005-c3)
- unresolved reference (artifact-SVC-005-c4)
- unresolved reference (service:SVC-005)

## Contract Changes
- change required
- change required
- change required
- change required
- change required
- change required

## Security and Quality
- Validate credential and personal-data handling against the story's acceptance criteria
- Verify the changed user flow against the stated accessibility criteria

## Verification Plan
- **US-004-ac-1**: When a caller invokes PATCH /api/trainers/{id}/status to activate or inactivate a trainer, TrainerApi must route the request through AuthZ and only allow the operation if the current user holds the appropriate MODULE.TRAINER.STATUS_TOGGLE style permission, otherwise return an authorization error without modifying the trainer record.
- **US-004-ac-2**: TrainerAppSvc, when handling a status change from PATCH /api/trainers/{id}/status, must update only the trainer status field in TrainerRepo while preserving all other trainer profile data and related audit metadata so that no profile information is lost during activation or inactivation.
- **US-004-ac-3**: TrainerDomainSvc must enforce that when a trainer is in an inactive state, any availability or eligibility calculations exposed to AllocationDomainSvc mark that trainer as not eligible for new allocations, and AllocationAppSvc must use this rule so that GET /api/allocation/workshops/{workshopId}/qualified-trainers never returns inactive trainers.
- **US-004-ac-4**: AllocationAppSvc together with AllocationDomainSvc must validate on each POST /api/allocation/workshops/{workshopId}/trainer and POST /api/allocation/workshops/{workshopId}/cotrainer that the target trainer is currently active according to TrainerRepo, and if inactive, reject the allocation request with a clear business error that can be mapped by ErrorHandler to a user facing message explaining that inactive trainers cannot be allocated.
- **US-004-ac-5**: When a trainer is reactivated via PATCH /api/trainers/{id}/status, TrainerDomainSvc must recalculate trainer eligibility so that subsequent calls to GET /api/allocation/workshops/{workshopId}/qualified-trainers and GET /api/trainers/search include that trainer again only if they satisfy other existing eligibility rules such as required certifications and availability windows.
- **US-004-ac-6**: On every successful trainer status change executed through TrainerAppSvc, AuditLogger must write an immutable entry via AuditRepo capturing at least the trainer identifier, previous status, new status, acting user, and a timestamp so that GET /api/admin/audit or any audit views can later show a complete history of trainer activation and inactivation events.