# Flow 2: Annual Contract Renewals
**Type:** Record-Triggered Flow (runs after the record is saved)
**Object:** Opportunity
**Built in:** Salesforce Developer Edition practice org (Summit Outdoor Supply scenario)

## The Request
The Sales Director at Summit Outdoor Supply said: *"We sell yearly gear supply contracts to schools, summer camps and outdoor clubs. When a contract closes, nobody remembers to follow up for renewal a year later, and we lose those customers to competitors. Can Salesforce remind us automatically?"*

## My Solution
I built a flow that creates a renewal opportunity for next year as soon as a deal is marked Closed Won. The renewal has the same account, owner and amount as the original deal, a close date 12 months later, and the Type set to Renewal. The sales team can then see every upcoming renewal in the pipeline.

## How I Built It
### Step 1: Prepared the data
- I added a new value, **Renewal**, to the Opportunity **Type** field. The standard list didn't have it. Now renewals can be reported separately from new business, which helps sales leaders track the renewal pipeline and renewal rate.
- I created test data first: an account called **Lakeside Summer Camp** and an opportunity called **Lakeside Camp Gear Contract** ($24,000, Stage Negotiation/Review, Type New Customer).

### Step 2: Set when the flow starts
I created a Record-Triggered Flow on the **Opportunity** object that runs when a record is created or updated.
- **Condition:** Stage equals Closed Won
- **When to run:** Only when a record is updated to meet the condition requirements. This stops the flow from creating a new renewal every time someone edits a deal that is already Closed Won.
- **Optimized for:** Actions and Related Records, because the flow creates a different record (the renewal) after the original deal is saved.

### Step 3: Created two formulas
- **RenewalCloseDate:** `ADDMONTHS({!$Record.CloseDate}, 12)` adds 12 months to the original close date.
- **RenewalName:** `{!$Record.Name} & " - Renewal"` adds " - Renewal" to the original deal name.

### Step 4: Added a Create Records step
I added a **Create Renewal Opportunity** step that creates a new Opportunity with these values:

| Field | Value |
| Name | RenewalName formula |
| Close Date | RenewalCloseDate formula |
| Account ID | Account from the original deal |
| Owner ID | Owner of the original deal |
| Amount | Amount from the original deal |
| Stage | Prospecting |
| Type | Renewal |

### Step 5: Tested and activated
- I ran **Debug** on the Lakeside opportunity with Stage changed to Closed Won. The start conditions were met and the Create Renewal Opportunity step ran with no errors.
- I activated the flow, then changed the real opportunity to **Closed Won**.
- The flow created **Lakeside Camp Gear Contract - Renewal** with the same account and $24,000 amount, a close date of 11/30/2027, and Stage Prospecting.

## Problems I Fixed
- **Missing fields:** After my first save, I had left out the **Amount** and **Type = Renewal** fields. Without them, the renewal would have had no amount and no Renewal label. I added both and activated the flow again.
- **Account ID and Owner ID values:** I had typed the values with extra spaces, so Salesforce was treating them as plain text instead of field references. I retyped them without spaces (`{!$Record.AccountId}` and `{!$Record.OwnerId}`) so they became proper references. I used the same fix for the Owner ID error I ran into in Flow 1.

## What I Learned
- Why a flow should only run when a record is updated to meet the conditions, to avoid duplicates
- How to use formulas to calculate dates and build text in a flow
- How to create a related record from a flow and fill in its fields
- Why preparing test data first saves time

## Screenshots
Screenshots taken during my work progress.

### Flow start conditions
![Flow start conditions](flow2-start-conditions.png)

### Create Renewal Opportunity: field values
![Create Records field values](flow2-create-records-fields.png)

### Debug run completed
![Debug completed](flow2-debug-completed.png)

### Original opportunity updated to Closed Won
![Stage updated to Closed Won](flow2-stage-updated-closed-won.png)

### Result: renewal opportunity created
![Renewal created](flow2-result-renewal-created.png)
