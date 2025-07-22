Adding a new instrument name is a Wikidata interaction enabled by UMIL. A Contributor is able to add a new instrument name for an instrument in a language available on Wikidata. The Contributor can complete this interaction entirely on the UMIL site.
The process happens in three stages:
1. A new instrument name is added to the UMILdb
2. The name is verified by a Reviewer using the django admin interface
3. The name is approved and uploaded to Wikidata by an Editor

See the sections below for greater detail on the workflow of each step !  
Consult the Data Model section of the UMIL Wiki to better understand the UMILdb architecture.

## New Name Entry to UMILdb
<img width="5500" height="350" alt="UMIL Wikidata User Flow" src="https://github.com/user-attachments/assets/464abd1e-ae9f-406c-a212-ac76718e6a0c" />

## New Name Verification

Our pipeline for verifying edits made ensures everything meets our quality standards for adding to our website and ultimately to Wikidata—as such, everything submitted to UMIL gets reviewed by one of our reviewers, passed up to an editor, and then added to UMIL. 

Curious about the pipeline? Here's a rough diagram of how it works:
<div align="center">
  <img src="https://github.com/user-attachments/assets/de35ad22-132e-461e-9d4e-8937c4525903" width="1000">
</div>

This pipeline is primarily concerned with preventing incorrect, crude, or repetitive information from making its way onto both UMIL and Wikidata. As such newly submitting instruments, instrument names, and images are reviewed by a reviewer, who will manually confirm the item as unique, not crude, matches the topic, and is likely valid. This has some space for interpretation, given the broad diversity of languages, dialects, and regional terminology. The reviewer will the make one of three decisions: approve, and send it onwards to the editor to make the final okay and addition to Wikidata and UMIL, request additional information or review, wherein the reviewer may ask you, the submitter, additional questions, or request insight and assistance from another reviewer, or reject your submission. 

You, the contributor, will be able to see your addition on UMIL immediately, but with a "Pending" flag. This means that the wider UMIL audience will be unable to see your contribution until it has been approved by the editor. 

Approval by the editor is the final step: items which have been reviewed are submitted for the editor's final approval or rejection. Once approved, they are completely pushed to both UMIL, where everyone will see the contribution, as well as to Wikidata.

## New Name Upload to Wikidata