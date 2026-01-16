This is the IP user journey for creating a property link via the frontend:

```mermaid
---
config:
  sequence:
    messageAlign: left
---
sequenceDiagram
  actor user as User
  
  box rgba(191,236,255, 0.1)
    participant plf as voa-property-linking-frontend
    participant pl as voa-property-linking
  end
  
  box rgba(205,193,255, 0.1)
    participant vmvf as vmv-frontend
    participant session@{ "type": "database" }
    participant vmv as vmv
  end
  
  box rgba(255,246,227, 0.1)
    participant att as business-rates-attachments
    participant attDb@{ "type": "database" }
  end
  
  box rgba(255,204,234, 0.1)
    participant up-init as upscan-initiate
    participant up-proxy as upscan-upload-proxy
  end
  
  participant dash as business-rates-dashboard
  participant mod as Modernised
  
  user ->> dash: Redirect from Government Gateway<br/>on successful login<br/>(GET /home)
  dash -->> user: Dashboard<br />(home.scala.html)
  user ->> vmvf: Click on<br/>'Add a property'<br/>(GET /search)
  vmvf -->> user: Find a property<br/>(search.scala.html)
  user ->> vmvf: Search by Postcode, Street and town, or Advanced<br/>(POST /search)
  vmvf -->> user: Search results<br/>(results.scala.html)
  user ->> vmvf: Click on<br/>'Add property'<br/>(GET /attempt-claim/:uarn)
  vmvf -->> plf: Redirect<br/>(GET /my-organisation/claim/property-links/capacity/:uarn)
  
  plf ->> vmv: Get property history<br/>(GET /rating-listing/api/properties/:uarn)
  vmv -->> plf: Property history
  plf ->> pl: Get generated submission ID<br/>(GET /submissionId/PL)
  pl -->> plf: Generated submission ID
  plf ->> session: Create new linking session
  plf -->> user: Add a property to your account<br/>(claimPropertyStart.scala.html)
  
  Note over user,plf: Begin form wizard
  user ->> plf: Click on 'Start now'<br/>(GET /my-organisation/claim/property-links/capacity/relationship)

  plf -->> user: Connection to the property:<br/>(relationshipToProperty.scala.html)
  user ->> plf: Answer 'What is your connection to the property?'<br/>(POST /my-organisation/claim/property-links/capacity/relationship)
  plf ->> session: Update property relationship
  plf -->> plf: Redirect<br/>(GET /my-organisation/claim/property-links/ownership)

  plf -->> user: When you became the owner or occupier of the property<br/>(ownershipToProperty.scala.html)
  user ->> plf: Answer 'On what date did you become the owner or occupier?'<br/>(POST /my-organisation/claim/property-links/ownership)
  plf ->> session: Update property ownership
  plf -->> plf: Redirect<br/>(GET /my-organisation/claim/property-links/occupancy)

  plf -->> user: Do you still own or occupy the property?<br/>(occupancyOfProperty.scala.html)
  user ->> plf: Answer 'Yes'<br/>(POST /my-organisation/claim/property-links/occupancy)
  plf ->> session: Update property occupancy
  plf -->> plf: Redirect<br/>(GET /my-organisation/claim/property-links/evidence)

  plf -->> user: Do you have a business rates bill for this property?<br/>(chooseEvidence.scala.html)
  user ->> plf: Answer 'Yes'<br/>(POST /my-organisation/claim/property-links/evidence)
  plf -->> plf: Redirect<br/>(GET /my-organisation/claim/property-links/evidence/RATES_BILL/upload)
  
  Note over plf,att: Initialise upload
  plf ->> att: Initiate upload request<br/>(POST /initiate-upload)
  att ->> up-init: Send upload settings (POST /upscan/v2/initiate)
  up-init -->> att: Upload template with signed S3 URL
  att -->> plf: Upload template with signed S3 URL
  plf -->> user: Upload your business rates bill<br/>(upload.scala.html)
  
  Note over user,up-proxy: User uploads file to upscan
  user ->> up-proxy: Choose file to upload and click 'Submit'<br/>(POST using signed S3 URL)
  up-proxy -->> plf: Redirect<br/>(GET /my-organisation/claim/property-links/evidence/RATES_BILL/upload/result?key=someKey)
  plf -->> user: Upload your business rates bill (with filenames and statuses, e.g. uploaded)<br/>(upload_result.scala.html)
  user ->> plf: Click on 'Continue'<br/>(POST /my-organisation/claim/property-links/evidence/RATES_BILL/upload/result/READY)
  plf -->> plf: Redirect<br/>(GET /my-organisation/claim/property-links/summary)
  plf -->> user: Check and confirm your details<br/>(declaration.scala.html)
  user ->> plf: Tick declaration box and click 'Confirm and send'<br/>(POST /my-organisation/claim/property-links/summary)
  
  Note over user,attDb: Update metadata in business-rates-attachments
  plf ->> att: Get attachment metadata<br/>(GET /attachments/:reference)
  att ->> attDb: Get attachment metadata
  attDb -->> att: Attachment metadata
  att -->> plf: Attachment metadata
  plf ->> att: Send enriched attachment metadata<br/>(PATCH /attachments/:reference)
  att ->> attDb: Update enriched attachment metadata
  plf ->> pl: Create property link<br/>(POST /property-links)
  pl ->> mod: Create property link<br />(POST /external-property-link-management-api/my-organisation/property-links)
  mod -->> pl: 202 Accepted
  pl -->> plf: 202 Accepted
  plf -->> plf: Redirect<br/>(GET /my-organisation/claim/property-links/confirmation)
  plf -->> user: Property claim submitted<br/>(linkingRequestSubmitted.scala.html)
```