# Flow 1: Closed Won Follow-Up Task
## Business Problem 
When a sale closes, sales reps at Summit Outdoor Supply often forget to send a welcome kit to the customers.
## Solution
A record-triggered flow automatically creates a follow-up task for the opportunity owner when an opportunity changes to Closed Won. The task is due 3 days later.
## How It Works
- **Trigger:** Opportunity is created or updated
- **Entry condition:** Stage equals Closed Won
- **Runs only when** a record is updated to meet the condition (prevents duplicate tasks)
- **Optimized for:** Actions and Related Records (runs after the opportunity is saved, so it can create a related Task)
- **Formula resource:** `DueDate = TODAY() + 3`
- **Action:** Create Records (Task)
  - Subject: Send Welcome Kit to Customers
  - Related To: the triggering Opportunity
  - Assigned To: the Opportunity Owner
  - Due Date: DueDate formula
  - Status: Not Started, Priority: Normal
## Testing 
- Updated an opportunity that was already Closed Won. The flow did not trigger, as expected.
- Debugged with an opportunity in Qualification stage changed to Closed Won (rollback mode). The task step ran successfully.
- Changed a real opportunity to Closed Won. The task was created, due in 3 days.

## Issues I Fixed During the Build
- **Error:** "OwnerId isn't compatible with the SObject element $Record." I had selected the Owner user record instead of the Owner ID field. Fixed by using `{!$Record.OwnerId}`.
- **Debug not triggering:** The test opportunity was already Closed Won. I Read the debug log's prior values, then retested with an opportunity in Qualification stage.

## Screenshots taken during my work progress, from building and troubleshooting to testing and the final result.
### Error I Fixed: Owner ID
![Owner ID error](flow1-error-ownerid.png)

### Debug Test 1: Not Triggered (opportunity was already Closed Won)
![Debug not triggered](flow1-debug-not-triggered.png)

### Debug Test 2: Completed Successfully
![Debug completed](flow1-debug-completed.png)

### Result: Task Created on the Opportunity
![Task created](flow1-result-task-created.png)
