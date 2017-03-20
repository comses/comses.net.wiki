Review workflow for the CoMSES computational model library that enables authors to submit a specific codebase version for a peer review certification process similar to PlOS One, i.e., a structural / software integrity review that minimally checks for:

1. Does the codebase have accompanying narrative documentation?
2. Is the code clean / well-written / well-commented? (formatted properly, etc.)
3. Can you run the model with the provided instructions?

Each of these questions has two other fields associated with it:

1. a select box "Does not meet standards", "Partially meets standards", "Fully meets standards"
2. Free form notes field

At the end, a final recommendation:
1. Do not certify / deny
2. Revise and resubmit
3. Certify / accept

#### Functional Specs

Candidate reviewers need to know about the specific model version being reviewed and have access to all of its metadata and associated files and be able to submit the review metadata, a series of standard option groups (Does not meet standards, Partially meets standards, Fully meets standards) - these are described in the modelreview_review_form function in model-review/includes/modelreview.pages.inc

####  Proposed Workflow

* CoMSES model author requests a review
* Review enter queue awaiting processing by a CoMSES Editor Manager
* CoMSES Editor Manager clicks on a case in New Requests queue
      * Editor Manager reviews case and assigns it to a standard CoMSES Editor for handling. (Currently all processing is handled by the Editor Manager, but once our review cases get busy enough, it would be nice to have the ability to delegate case processing.)
* CoMSES Editor selects candidate reviewers to invite
      * Candidate reviewers can be a Full CoMSES Member, any user that has published a model in the Model Library, or an outside individual not registered on the site. (All reviewers who accept the model review will gain full CoMSES member status if they do not already possess that status.)
      * The Editor needs to be able to search the pool of candidate reviewers by searching or browsing on metadata, such as skills listed on their user profiles or based on keywords with their published models. 
      * Candidate listings also need to display other bookkeeping data, such as how many times they have previously been invited, accepted, and declined to review models.
      * Outside candidates can be provided by entering their name and email address. If a non-registered user is invited to perform a review they are given a fast-track link that, if they accept the offer to review the model, registers them as a full CoMSES member.
      * If a user who has published a model in the Model Library who is not a full CoMSES member accepts the offer to review a model, that user is then registered as a full CoMSES member.
* CoMSES Editor selects N candidates from the pool and clicks a button to send an email to them inviting them to review the model. The existing email templates are currently stored in the DB, accessible via admin/config/comses_settings/modelreviews/templates
* The email invitation offers the candidate a choice to accept or decline the review. If the candidate reviewer declines the review, they can submit additional suggested reviewers (in a single textfield to be shown to the CoMSES Editor).
      * If a candidate declines to review, the Editor is notified and he or she must select a new candidate to send an invitation.
* Each reviewer is given X days to complete their review. (Actual value should probably be added as a setting to module admin page.)
      * A reminder email should be sent to a reviewer after X-Y days to remind them to complete their review.
      * As each reviewer submits their model review, an email is sent to the Editor Manager, informing them.
* Once all N reviewers have completed their reviews, the Editor is notified that their attention is required on the case.
* Editor reviews case and the reviewer recommendations. He/she makes a determination on whether the model certification should be Certified, Declined, or if Revisions Required. The Manager provides appropriate notes to the author and sends the decision and relevant review info.


***


* If the case is “Revisions Required” the author is asked to make the requested changes. Once the author feels the model is ready for re-review, they click a button on the review page to request the re-review.
* The Reviewers are notified to review the model.
* Reviewers complete their reviews and provide their recommendations on the changes. Editor is notified.
* Editor again reviews case and makes a determination.


***


* If the review is determined to be “Certified”, Editor Manager closes case, the model is flagged as Certified, the Editor generates  a Handle for the model, and an email is sent informing the author.


***


* If the review is determined to be “Declined”, the case is closed, and an email is sent to the author notifying them of the decision.

####  Model Review Roles

* all CoMSES Members
      * from the Model Library Module
      * Can submit models for review.
* CoMSES Editor Manager
      * specific to the Model Review Module
      * Delegates/Assigns all user requested model reviews to CoMSES Editors
* CoMSES Editor
      * specific to the Model Review Module
      * Manages an individual model review case
      * Finds reviewers for the model
* full CoMSES Members
      * from the Model Library Module
      * Serve as individual reviewers if they accept the model to review

####  Model Review Settings Options
* num_reviewers
      * integer
      * the default number of reviewers for a model review
* days_for_review
      * integer
      * the number of days the reviewers have to submit the review before receiving daily notifications
* email_notifications
      * boolean
      * should this module be able to send out emails 
      * used for debugging and the dev server
* disable_model_reviews
      * boolean
      * prevents users from submitting additional models for review when true
      * used for debugging purposes

#### Model Review Status Codes

When a model review is requested, some additional metadata needs to be created to keep track of the requested model review:

1. date created
2. assigned editor
3. status:
    * Review Requested - Model author would like model to be reviewed
    * Review Invites Pending - CoMSES editor has assigned an editor and sent invitations out to candidate reviewers. Each candidate reviewer invited also has sub-statuses that need to be tracked.
         * Reviewer Declined
         * Reviewer Accepted
    * Review Processing - Candidate reviewers have accepted the review of the model and are working on their reviews
    * Review Completed - Candidate reviewers have all submitted their reviews, model review is ready for editorial decision.
4. Actions
    * Return to Author for Revision - CoMSES editor requests author revisions to the model version before new review
    * Model Certified - ABM is shiny enough
    * Certification Denied - ABM is not shiny enough

On Revision Completed, Re-Review requested - once a model author has completed requested revisions they need to be able to resubmit the model for review. Create a workflow for resubmit that links the resubmission to its parent submission.

### New issues

* model certification and review: certified badge on model if any version is certified. The version that was reviewed gets a text tag "Reviewed on mm/dd/yyyy (by ???)"
* 

