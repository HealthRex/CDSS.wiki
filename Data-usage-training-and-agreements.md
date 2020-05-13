Before accessing or analyzing patient health information, you must complete the following steps.
1. [Collaborative Institutional Training Initiative (CITI)](https://about.citiprogram.org/en/homepage/) Biomedical Research Training
2. [Stanford Training and Registration System (STARS)](https://axess.sahr.stanford.edu/group/guest/stars-training) HIPAA Training
3. [Data Privacy Obligations Statement](https://redcap.stanford.edu/plugins/approvals/privacy/index.php?record=248) Link to "Collaborator Attestation"
4. [Data Privacy Attestation for PHI](https://redcap.stanford.edu/plugins/approvals/privacy/index.php?irb=47618&version=196298) If you will need access to identifiable patient data (e.g., notes, real dates, access logs), then you will need to complete this additional attestation and have the PI add you as personnel to an approved [IRB protocol](https://eprotocol.stanford.edu/mydashboard). This can usually be completed within a few days.
5. [Data Privacy Attestation for STARR-OMOP](https://redcap.stanford.edu/plugins/approvals/privacy/?record=2192&version=0
) If you want access to the STARR-OMOP deidentified database that's more regularly updated by Research IT in the OMOP common data model, including clinical note keyword extractions.


### CITI Biomedical Research Training
1. Register with your Stanford SUNet ID.
1. Complete the course on "Biomedical Responsible Conduct of Research."
2. Email a link to the Completion Certificate to jonc101@stanford.edu (subject: Biomedical Responsible Conduct of Research Certificate).

### STARS HIPAA Training
1. Complete the self-paced course on HIPAA/Protecting Patient Privacy.
2. Email a copy of your completion certificate to jonc101@stanford.edu

### Health Data Protection / Hard Drive Encryption
- Any computers you use to work on health data must be encrypted. This is usually a transparent option that is easy to turn on in the background and is generally a good idea anyway in case your computer gets lost or stolen.
- Web link below should help you figure out if you’ve setup encryption properly. If you install Stanford’s BigFix program, it walks through most of the steps.
https://med.stanford.edu/datasecurity/amie/
- I'd recommend working on a (laptop) computer with at least 16gb RAM and 512gb hard drive. I can help you get this if you do not already have it.


***

Notes to Admin on how to Respond to someone trying above for access

Then one someone wants to access our databases, 
1. I’ll forward to you to direct them to the above link to complete the training and attestations
2. They send us copies of their CITI and HIPAA training certificates which we save in a shared GoogleDrive folder. 
3. If they’re accessing protected health information (not just deidentified data), then they also need to be added to IRB personnel list. You’ve been set as admin contact on IRB-47618. 
https://eprotocol.stanford.edu/mydashboard
    * There will need to “Start Modification,”
    * State change is just “Personnel update / addition” with no change in risk or conflicts
    * lookup and add the person under Personnel Info
    * Set their “CITI training completed” to Yes
    * Click / Confirm the Obligations statement
    * Submit the revised Protocol for review
4. For access to our non-PHI (deidentified) data resources, you’ll need to use this management interface to grant people BigQuery Data Viewer and Job User roles
https://console.cloud.google.com/iam-admin/iam?authuser=1&folder=&organizationId=&project=mining-clinical-decisions
5. For access to our PHI (potentially identified) patient data, you’ll need to add them as bq-users via this workgroup interface
https://workgroup.stanford.edu/main/WGApp
