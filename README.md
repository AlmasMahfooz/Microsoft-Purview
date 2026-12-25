
### Applied Skills for Microsoft-Purview 

 &ensp; ![](/Images/passed.png)

#### Microsoft Applied Skills: Implement information protection and data loss prevention by using Microsoft Purview
<a href="https://learn.microsoft.com/en-us/credentials/applied-skills/implement-information-protection-and-data-loss-prevention-by-using-microsoft-purview/">Applied Skill</href>

###  Performance by task
1.Create a custom sensitive information type<br>
2.Create and publish a sensitivity label<br>
3.Create and assign an auto-labeling policy<br>
4.Create a DLP policy<br>

To prepare for this Applied Skill there are 4 labs provided by microsoct<br>

<a href="https://microsoftlearning.github.io/SC-5003_Information-protection-and-Data-Loss-Prevention/"> Lab Exercises</href><br>
Exercise 0 - Prepare your environment for administration	<br>
Exercise 1 - Create a custom sensitive information type	<br>
Exercise 2 - Create and publish a sensitivity label	<br>
Exercise 3 - Create a data loss prevention (DLP) policy	<br>

For Applied Skill Exercise 2 is break into two separate task 2 and 3.


### 1.Create a custom sensitive information type (SIT)
SIT is a detection rule that scans files, emails, and chats to spot specific kinds of sensitive data—like ID numbers, payment cards, or secrets—so Purview knows what to protect.

SIT is used in<br>
1.DLP policies<br>
2.Sensitivity Labels<br>
3.Insider risk management<br>
4.Communication compliance<br>
5.Auto-labeling policies<br>
6.Microsoft Priva<br>

<a href="https://learn.microsoft.com/en-us/purview/sit-sensitive-information-type-learn-about">SIT Short Video</a><br>
<a href="https://www.youtube.com/watch?v=tVTTUgNP4NY">Custom SIT creation</a>


## Task 1 "**Create a custom sensitive information type**"  Lab steps<br>
below link provide detailed steps for the process of custom sensitivity information typr creation.<br>
<a href="https://microsoftlearning.github.io/SC-5003_Information-protection-and-Data-Loss-Prevention/Instructions/Labs/LAB_Ex01_Sensitive_Information_Types.html">Lab 1</a>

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

![](/Images/SITs.png)

## Test
Use synthetic test text only—don’t paste anyone’s real SSN into the test.

Open SIT1 and choose its test option. In Microsoft Purview, open the sensitive information type you created and select Test (the exact button or menu label may vary). This lets you check the pattern against sample text without using it to scan real content.

Try a positive example. Paste: Contoso test record: 123-45-6789. This puts a keyword from Dictionary1 next to an SSN-formatted value, so the pattern should match if Func_ssn recognizes that format. Treat 123-45-6789 as test data only; don’t assume it is safe for use outside a controlled test.

Check the 200-character limit. Try another sample with the keyword and SSN-formatted value separated by more than 200 characters. It should not match, because the two elements are outside the configured proximity.

Try a sample without a keyword. For example: Test record: 123-45-6789. It should not match this pattern because the primary keyword element is missing.

If the positive example doesn’t match, check that Dictionary1 contains the words exactly as intended, Func_ssn is configured as the supporting element, and the pattern was saved.


## Task 2 "**Create and publish a label**"  Lab steps<br>
Below link provide the example of label creation and while doing Applied skill these steps will be a good reference point to complete a task.    <br>
<a href="https://microsoftlearning.github.io/SC-5003_Information-protection-and-Data-Loss-Prevention/Instructions/Labs/LAB_Ex02_Sensitivity_Labels.html">Lab 2</a>

Create a sensitivity-label hierarchy in Microsoft Purview with Private as the top-level label and Internal and External as its sublabels. Internal should add a centered “internal private” header to documents. External should encrypt content, prevent recipients from editing it, and expire access after 14 days. Both sublabels should apply to emails and files.

#### Steps
Open the sensitivity-label settings.
In the Microsoft Purview portal, go to Solutions > Information Protection > Sensitivity labels and choose Create a label. This is where you define labels and their protection settings.

#### Create the parent label, Private.
Enter Private as the label name and set its priority to the highest level required by your organization. This creates the top level under which the more specific labels will be organized.

#### Choose the label’s scope.
Enable Files and Emails when asked what the label applies to. This makes the label available for both document and email content.

#### Create the Internal sublabel.
Add Internal under Private. In its content-marking settings, add the header text internal private and set its position to center; this visibly marks documents labeled Internal.

#### Create the External sublabel.
Add External under Private, keeping Files and Emails in its scope. Configure its protection settings so the content is encrypted and recipients have Viewer (read-only) permissions, which prevents them from changing the protected content.

#### Set access expiration to 14 days.
In the External label’s encryption or access settings, set user access to expire two weeks after the label is applied. This limits how long recipients can open the protected content.

#### Require authenticated, signed-in users.
Configure access so recipients must authenticate with a supported account and sign in to view the content; don’t allow anonymous access. The exact wording of these options can vary in the portal.

#### Review and create the labels.
Confirm the parent-child structure, scopes, header, encryption, permissions, and expiration, then save the labels. This applies the configuration in Purview, but users may not see the labels in Office apps until they are published through a sensitivity-label policy.

#### Publish the labels to the intended users.
Create or update a label policy that includes Private and its sublabels, and assign it to the appropriate users or groups. This makes the labels available for people to apply in supported apps.

![](https://github.com/AlmasMahfooz/Microsoft-Purview/blob/main/Images/sensitivity%20labels.png) <br>
![](https://github.com/AlmasMahfooz/Microsoft-Purview/blob/main/Images/Sensitivity%20Label%20group.png) <br>

![](https://github.com/AlmasMahfooz/Microsoft-Purview/blob/main/Images/create%20pattern.png) <br>

![](https://github.com/AlmasMahfooz/Microsoft-Purview/blob/main/Images/content%20marking.png) <br>


## Test 3 "Create and assign an auto-labeling policy"
Below steps shows how auto labeling can be created and assign. While doing task in Applied skill to create policy and assign the label follow the details as per the task requirement.<br>
<a href="https://microsoftlearning.github.io/SC-5003_Information-protection-and-Data-Loss-Prevention/Instructions/Labs/LAB_Ex02_Sensitivity_Labels.html#task-5--configure-auto-labeling">Lab Configure auto-labeling</a><br>

![](https://github.com/AlmasMahfooz/Microsoft-Purview/blob/main/Images/AutoLabeling.png) <br>

## Test 4 "Create a DLP policy"
Below steps shows how dlp policy be created and assign. While doing task in Applied skill to create dlp policy  follow the details as per the task requirement.<br>
<a href="https://microsoftlearning.github.io/SC-5003_Information-protection-and-Data-Loss-Prevention/Instructions/Labs/LAB_Ex03_DLP_policies.html#task-1--create-a-dlp-policy-in-simulation-mode">Lab DLP Policy</a>
<br>
