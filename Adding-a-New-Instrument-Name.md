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

## A Language Code in UMIL
Inherent from [Wikimedia - language codes](https://www.wikidata.org/wiki/Help:Wikimedia_language_codes/lists/all):
- uses QIDs (Wikidata items) as the primary identifiers for languages,
- and associates them with multiple kinds of language codes used in practice, including:
    - ISO 639 codes,
    - IETF / BCP-47 language tags,
    - historical or legacy tags used by Wikimedia projects.
As a result, language codes that look similar (e.g. `zh`, `zh-TW`, `zh-Hant`) may represent different conceptual layers, such as:
- a language family or macro-language,
- a specific spoken language,
- a writing system,
- or a region-specific standard.

## Understanding the Chinese (Sinitic) language family in UMIL
- `zh`: Chinese / 中文
    - `lzh`: Classical Chinese 文言文
    - Region-based standards
        - `zh-cn`: China 中國大陸
        - `zh-hk`: Hong Kong 香港
        - `zh-mo`: Macao 澳門
        - `zh-my`: Malaysia 馬來西亞
        - `zh-sg`: Singapore 新加坡
        - `zh-tw`: Taiwan 台灣
    - Writing systems
        - `zh-hans`: Simplified Chinese 簡體字
        - `zh-hant`: Traditional Chinese 繁體字
- `nan`: Southern Min / Minnan 閩南語
    - `nan-hant`: Traditional script 繁體字
    - `nan-hani`: Han characters 漢字（含簡繁）
    - `nan-latn-pehoeji`: Pe̍h-ōe-jī 白話字
    - `na`n-latn-tailo`: Tailo 台羅拼音
- `yue`: Yue Chinese 粵語
    - `yue-hant`: Traditional script 繁體字
    - `yue-hans`: Simplified script 簡體字
- `wuu`: Wu Chinese 吳語
    - `wuu-hant`: Traditional script 繁體字
    - `wuu-hans`: Simplified script 簡體字
- `gan`: Gan Chinese 贛語
    - `gan-hant`: Traditional script 繁體字
    - `gan-hans`: Simplified script 簡體字
- `hak`: Hakka Chinese 客語
    - `hak-hant`: Traditional script 繁體字
    - `hak-hans`: Simplified script 簡體字
    - `hak-latn`: Latin script 拉丁字母
- `cdo`: Mindong 閩東語
    - `cdo-hant`: Traditional script 繁體字
    - `cdo-latn`: Latin script 拉丁字母
- `cpx`: Puxian 莆仙語
    - `cpx-hant`: Traditional script 繁體字
    - `cpx-hans`: Simplified script 簡體字
    - `cpx-latn`: Latin script 拉丁字母

## Guideline to Selecting the Language Code for Sinitic Language Family 漢藏語系語言代碼選擇指引
### [Not recommended language codes](https://www.wikidata.org/wiki/Help:Languages#Language_codes_that_should_not_be_used) 不建議使用的語言代碼
- `zh-classical` → use `lzh`
- `zh-min-nan` → use `nan`
- `zh-yue` → use `yue`
### How to choose a language code 如何選擇語言代碼
- Large categories are the last choice: codes such as `zh`, `nan`, `cpx`, etc. are too broad and should only be used when no more specific option is available. 語言大類為最後選擇：如 `zh`、`nan`、`cpx` 等代碼過於籠統，僅在沒有更具體選項時使用。
- Mandarin / Chinese 普通話 / 中文
    - Prefer region-based codes 優先使用地區代碼: e.g. `zh-cn`, `zh-tw`, `zh-hk`
    - If the region is unknown, use writing-system codes 若無法確定地區，使用書寫系統代碼: `zh-hant`, `zh-hans`
- Non-Mandarin Sinitic languages (“dialects”): select language codes by writing system 方言（非普通話的漢語支語言）依書寫系統選擇語言代碼
    * Traditional characters 繁體字: `*-hant`
    * Simplified characters 簡體字: `*-hans`
    * Han characters (unspecified) 漢字（未區分): `*-hani`
    * Latin-based romanization 拉丁字母拼寫: `*-latn-*`
