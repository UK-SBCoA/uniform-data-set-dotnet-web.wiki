After all forms are finalized (pass validation according to the [form contract](https://github.com/UK-SBCoA/uniform-data-set-dotnet-web/blob/edee7c728a9f18eeed842b7e003cc832d4af5b20/src/UDS.Net.Services/DomainModels/Visit.cs#L99)) then the visit can be finalized. All the data bundled up from a visit is referred to as a "packet."

## Visit/packet statuses
| Status | Description |
| ----- |---- |
| Pending | Since last form change, no attempts have been made to finalize |
| Finalized | Finalized entire packet since last form finalization |
| Submitted | Submitted at least once, pending error checks from the latest submission |
| FailedErrorChecks | Latest submission has failed error checks |
| PassedErrorChecks | Latest submission passed error checks |
| Frozen | Data freeze |

## Changing packet status 
([UDS.Net.Services.DomainModels.Visit.TryUpdateStatus(PacketStatus status)](https://github.com/UK-SBCoA/uniform-data-set-dotnet-web/blob/edee7c728a9f18eeed842b7e003cc832d4af5b20/src/UDS.Net.Services/DomainModels/Visit.cs#L221))

Statuses can be changed in a variety of ways:

1. All forms are finalized, packet passes validation, packet status changes to `Finalized`.
2. A form is changed in a finalized packet, packet status changes back to `Pending`.
3. A packet submission is created, packet status changes to `Submitted.` Packet status cannot be changed pending, only to `FailedErrorChecks` or `PassedErrorChecks`.
4. Validation is received after packet submission from NACC with an error count. If the error count == 0, packet status changes to `PassedErrorChecks` otherwise `FailedErrorChecks`.
5. NACC emails errors after the fact, packet status can be changed to `FailedErrorChecks` at any time before freeze.
6. All packets that have passed error checks and are included in the data freeze, packet status changes to `Frozen`. No further changes are allowed on the packet or forms within.

## Packet details in Submitted status
![Screenshot 2025-03-28 at 7 53 47 AM](https://github.com/user-attachments/assets/1c9b5952-b077-420b-871e-aed5ee71d735)

## Packet status validation checks
([UDS.Net.Forms.Model.PageModels.FormPageModel](https://github.com/UK-SBCoA/uniform-data-set-dotnet-web/blob/edee7c728a9f18eeed842b7e003cc832d4af5b20/src/UDS.Net.Forms/Models/PageModels/FormPageModel.cs#L116))

```
if (!visit.TryUpdateStatus(PacketStatus.Pending))
{
     ModelState.AddModelError($"{BaseForm.GetType().Name}.Status", $"Form cannot be modified because packet is in {visit.Status.ToString()} status.");
}
```
![Screenshot 2025-03-28 at 7 56 35 AM](https://github.com/user-attachments/assets/30eb0d64-25a9-4cd8-96cc-63af222bb042)

