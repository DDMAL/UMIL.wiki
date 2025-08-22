Adding a new instrument name is a Wikidata interaction enabled by UMIL. A [Contributor](https://github.com/DDMAL/UMIL/wiki/Terminology#contributor) is able to add a new instrument name for an instrument in a language available on Wikidata. The [Contributor](https://github.com/DDMAL/UMIL/wiki/Terminology#contributor) can complete this interaction entirely on the UMIL site.
The process happens in three stages:
1. A new instrument name is added to the [[UMIL Database]]
2. The name is verified by a [Reviewer](https://github.com/DDMAL/UMIL/wiki/Terminology#reviewer) using the django admin interface
3. The name is approved and uploaded to Wikidata by an [Editor](https://github.com/DDMAL/UMIL/wiki/Terminology#editor)

See the sections below for greater detail on the workflow of each step !  
Consult the [[UMIL Database]] section of the UMIL Wiki to better understand the database architecture.

## New Name Entry to UMILdb

The only part of the new instrument name process that is visible to a [Contributor](https://github.com/DDMAL/UMIL/wiki/Terminology#contributor) is the initial name entry to the UMILdb. A [Contributor](https://github.com/DDMAL/UMIL/wiki/Terminology#contributor) will click the "Add Instrument Name" button on the Instrument Detail page and fill in the required fields.

<table>
  <tr>
    <td><img src="https://github.com/user-attachments/assets/b80a3aa9-c589-4360-95f8-1406f49dbbd5" width="700" /></td>
    <td><img src="https://github.com/user-attachments/assets/2947934b-fba0-4481-9fef-20d8a55a2c40" width="700" /></td>
  </tr>
</table>

For more information about what qualifies as a "source", check out the [[FAQ]] section of the Wiki !

<div align="center">
<img width="5500" height="300" alt="New name to UMILdb User Flow" src="https://github.com/user-attachments/assets/464abd1e-ae9f-406c-a212-ac76718e6a0c" />
</div>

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

When new names have been approved, they will appear as a list on the 'Upload' page.  
The 'Upload' page is only accessible to Editors.
