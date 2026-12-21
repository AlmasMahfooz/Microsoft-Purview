### Applied Skills for Microsoft-Purview 


#### Microsoft Applied Skills: Implement information protection and data loss prevention by using Microsoft Purview
<a href="https://learn.microsoft.com/en-us/credentials/applied-skills/implement-information-protection-and-data-loss-prevention-by-using-microsoft-purview/">Applied Skill</href>


###  Performance by task
Create a custom sensitive information type<br>
Create and assign an auto-labeling policy<br>
Create and publish a sensitivity label<br>
Create a DLP policy<br>

### Create a custom sensitive information type (SIT)
SIT is a detection rule that scans files, emails, and chats to spot specific kinds of sensitive data—like ID numbers, payment cards, or secrets—so Purview knows what to protect.

SIT is used in<br>
1.DLP policies<br>
2.Sensitivity Labels<br>
3.Insider risk management<br>
4.Communication compliance<br>
5.Auto-labeling policies<br>
6.Microsoft Priva<br>

<a href="https://learn.microsoft.com/en-us/purview/sit-sensitive-information-type-learn-about">SIT Short Video</a>

![](/Images/task.png)<br>

Task "**Create a custom sensitive information type**"  Lab steps<br>
<a href="https://microsoftlearning.github.io/SC-5003_Information-protection-and-Data-Loss-Prevention/Instructions/Labs/LAB_Ex01_Sensitive_Information_Types.html">Lab1</a>

#### Open Microsoft Purview.
Sign in to Microsoft Purview, then go to Solutions > Information protection > Data classification > Classifiers.

#### Open Sensitive information types.
Select Sensitive info types, then choose Create sensitive info type to start creating SIT1.

#### Enter the basic details.
Name the type SIT1 and add a short description. This identifies the rule in the sensitive information type list.

#### Create a new pattern.
Select Add a pattern, then configure the detection elements. A pattern combines the primary and supporting elements to identify a match.

#### Add the primary keyword dictionary.
Create a keyword dictionary named Dictionary1 containing exactly: Contoso, Litware, and Adventureworks. Use this dictionary as the primary element so each of these words can trigger the rule.

#### Add the SSN function as a supporting element.
Add Func_ssn as a supporting element. This requires the pattern to find an SSN-like value near one of the dictionary keywords.

#### Set the proximity to 200 characters.
Configure the primary and supporting elements to appear within 200 characters of each other. This prevents unrelated matches from being accepted.

#### Set the confidence level to Medium.
Set the pattern’s confidence level to Medium. This balances match accuracy and detection coverage.

#### Save and test the sensitive information type.
Review all settings, save SIT1, and test it with text containing a dictionary word and Func_ssn value. The text should match only when both elements are within 200 characters.

### Test
Use synthetic test text only—don’t paste anyone’s real SSN into the test.

Open SIT1 and choose its test option. In Microsoft Purview, open the sensitive information type you created and select Test (the exact button or menu label may vary). This lets you check the pattern against sample text without using it to scan real content.

Try a positive example. Paste: Contoso test record: 123-45-6789. This puts a keyword from Dictionary1 next to an SSN-formatted value, so the pattern should match if Func_ssn recognizes that format. Treat 123-45-6789 as test data only; don’t assume it is safe for use outside a controlled test.

Check the 200-character limit. Try another sample with the keyword and SSN-formatted value separated by more than 200 characters. It should not match, because the two elements are outside the configured proximity.

Try a sample without a keyword. For example: Test record: 123-45-6789. It should not match this pattern because the primary keyword element is missing.

If the positive example doesn’t match, check that Dictionary1 contains the words exactly as intended, Func_ssn is configured as the supporting element, and the pattern was saved.
