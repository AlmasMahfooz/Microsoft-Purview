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

### Open Microsoft Purview.<br>
Sign in to Microsoft Purview, then go to Solutions > Information protection > Data classification > Classifiers.

### Open Sensitive information types.<br>
Select Sensitive info types, then choose Create sensitive info type to start creating SIT1.

### Enter the basic details.<br>
Name the type SIT1 and add a short description. This identifies the rule in the sensitive information type list.

### Create a new pattern.<br>
Select Add a pattern, then configure the detection elements. A pattern combines the primary and supporting elements to identify a match.

### Add the primary keyword dictionary.<br>
Create a keyword dictionary named Dictionary1 containing exactly: Contoso, Litware, and Adventureworks. Use this dictionary as the primary element so each of these words can trigger the rule.

### Add the SSN function as a supporting element.<br>
Add Func_ssn as a supporting element. This requires the pattern to find an SSN-like value near one of the dictionary keywords.

### Set the proximity to 200 characters.<br>
Configure the primary and supporting elements to appear within 200 characters of each other. This prevents unrelated matches from being accepted.

### Set the confidence level to Medium.<br>
Set the pattern’s confidence level to Medium. This balances match accuracy and detection coverage.

### Save and test the sensitive information type.<br>
Review all settings, save SIT1, and test it with text containing a dictionary word and Func_ssn value. The text should match only when both elements are within 200 characters.

### Test
