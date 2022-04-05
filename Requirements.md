## Glossary

* **User:** *A person who uses or interacts with the application.*
* **Doctor:** *Health care professionals from different specialties.*
* **Patient:** *An individual under certain medical care.*
* **Disease:** *A pathological process, deviation from a biological norm.*
* **Illness:** *A feeling or an experience of unhealth which is entirely personal, interior to the person of the patient (No disease can be found.).*
* **Symptom:** *Any indication of disease perceived by the patient.*
* **Drug:** *Any substance, other than food, used in the prevention, diagnosis, alleviation, treatment, or cure of disease.*
* **Authentication:** *The ability to prove that a user is who that person claims to be.*
* **Forum:** *A medium of open discussion or expression of ideas.*
* **KVKK:** *The Law on the Protection of Personal Data No. 6698 in Turkey*


## 1.Functional Requirements
<ul>

### 1.1 User Requirements




<ul>
<details>

<summary><strong>1.1.1 Authentication</strong></summary>



* **1.1.1.1 Sign Up** 
  * **1.1.1.1.1** *Users shall provide their official name, surname, and date of birth.*

  * **1.1.1.1.2** *Users shall provide a nickname and e-mail account.*

  * **1.1.1.1.3** *Users shall set a password that is longer than 8 characters and contains at least one upper case letter, one lower-case letter, and one number.* 
  * **1.1.1.1.4** *Users shall confirm the password by writing the same password again.* 
  * **1.1.1.1.5** *Verification codes shall be sent to the email accounts after clicking the "Sign Up" button at the end of the registration page.*
  * **1.1.1.1.6** *Users shall write their verification codes to the page that is shown after the Sign-Up button is clicked.*
  * **1.1.1.1.7** *Users shall be able to select whether they want their official name and surnames to be public or private for other users while registering.*
  * **1.1.1.1.8** *Users shall be able to set 125x125 size profile photos while registering.*
  * **1.1.1.1.9** *Doctors shall be able to register via a special Sign-Up page that is shown after selecting the "I am a doctor" button that is at below the "Sign Up" button.*
  * **1.1.1.1.10** *Doctors shall not be able to select their official names and surnames as private for other users.*
  * **1.1.1.1.11** *Doctors shall provide the same information that users provide.*
  * **1.1.1.1.12** *Doctors shall provide their medical school diploma photo and national ID information for verification.*
  * **1.1.1.1.13** *Doctors shall write the verification code that is sent to their e-mails.*
  * **1.1.1.1.14** *Admins shall be able to validate doctors' information after sign-up is done.*
  * **1.1.1.1.15** *Doctors shall be able to access their accounts after the validation.*


* **1.1.1.2. Sign In**

  * **1.1.1.2.1** *Users shall provide their e-mails and passwords for signing in.*

  * **1.1.1.2.2** *Users shall get a warning message which is " Your e-mail or password is wrong." after the provided e-mail or password is wrong.*
  * **1.1.1.2.3** *Users shall see the main page after signing in successfully.*
  * **1.1.1.2.4** *Users shall be able to reset their passwords when they forgot using the "I forgot my password" mechanism.*

* **1.1.1.3. Reset Password**

  * **1.1.1.3.1** *Users shall provide their e-mail accounts for resetting their passwords.*

  * **1.1.1.3.2** *Users shall be able to select a new password after verifying the code that is sent to their emails.*

</details>

<details>
<summary><strong>1.1.2. User Interactions</strong></summary>

* **1.1.2.1 Forum**

  * **1.1.2.1.1** *Users shall be able to create discussion threads.*

  * **1.1.2.1.2** *Users shall be able to comment under other users' post and comments.*
  * **1.1.2.1.3** *Users shall add a title while creating discussion threads.*
  * **1.1.2.1.4** *Users shall add body text to their posts and comments.*
  * **1.1.2.1.5** *Users shall be able to add images to their posts and comments..*
  * **1.1.2.1.6** *Users shall select categories of their posts from a specified set of categories.*
  * **1.1.2.1.7** *Users shall be able to share location in their posts and comments..*
  * **1.1.2.1.8** *Users shall be able to read a post shared by another user.*
  * **1.1.2.1.9** *Users shall be able to edit their posts and comments.*
  * **1.1.2.1.10** *Users shall be able to delete their posts and comments.*
  * **1.1.2.1.11** *Users shall be able to report other users' posts and comments.*
  * **1.1.2.1.12** *Users shall be able to upvote other users' posts and comments.*
  * **1.1.2.1.13** *Admins shall be able to delete any post or comment.*
  * **1.1.2.1.14** *Doctors shall be able to change the categories of any post.*
  * **1.1.2.1.15** *Users shall be able to see all discussion threads.*
  * **1.1.2.1.16** *Users shall be able to refer to an external link in their posts or comments using hyperlinks.*
  * **1.1.2.1.17** *Users shall get a notification after their posts are commented, upvoted, or deleted.*
  * **1.1.2.1.18** *Admins shall get a notification after a post is reported.*
  * **1.1.2.1.19** *Users shall see doctors' comments on posts as top comments.*
  * **1.1.2.1.20** *Users shall be able to follow or unfollow other users.*
  * **1.1.2.1.20** *Users shall be able to block or unblock other users.*


* **1.1.2.2 Chatting**

  * **1.1.2.2.1** *Users shall be able to send text messages to other users via chat.*

  * **1.1.2.2.2** *Users shall be able to send images to other users via chat.*
  * **1.1.2.2.3** *Users shall be able to send locations to other users via chat.*
  * **1.1.2.2.4** *Users shall be able to see only chat messages of themselves, not other users.*

* **1.1.2.3 Chatbot**
  
  * **1.1.2.3.1** *Users shall be able to ask a question to the chatbot at any time.*

  * **1.1.2.3.2** *Users shall be able to ask pre-determined questions suggested by chat bot.*
  * **1.1.2.3.3** *Users shall be able to see their previous messages to chatbot.*

* **1.1.2.4 Profile Pages**
  
  * **1.1.2.4.1** *Users shall have a profile page.*

  * **1.1.2.4.2** *Users shall be able to log out from their profile pages.*
  * **1.1.2.4.3** *Users shall see other users' user type from their profile pages.*
  * **1.1.2.4.4** *Users shall see other users' avatars from their profile pages.*
  * **1.1.2.4.5** *Users shall see other users' past comments and post from their profile pages.*
  * **1.1.2.4.6** *Users shall have their nicknames visible on their profile pages.*
  * **1.1.2.4.7** *Doctors shall have their real names visible on their profile pages.*
  * **1.1.2.4.8** *Users shall have a label above their avatars that indicates they are general users.*
  * **1.1.2.4.9** *Doctors shall have a label above their avatars that indicates they are doctors.*
  * **1.1.2.4.10** *Admins shall have a label above their avatars that indicates they are admins.*
</details>
<\ul>



</ul>
</ul>

<ul>

### 1.2 System Requirements

<ul>

<details>
<summary><strong>1.2.1. Search</strong></summary>

* **1.2.1.1.** *System shall provide a searching mechanism that all users can use to search.*

* **1.2.1.2.** *The system should accept a list of keywords and return a list of posts whose header, semantic tags or descriptions contain any of the given keywords*
* **1.2.1.3.** *The system should provide a filtering mechanism by considering the semantic tags and radius of a given geolocation.*
* **1.2.1.4.** *System shall provide a functionality for searching by the names of the doctors.*
* **1.2.1.5.** *Search results shall be able to be reordered by like counts.*
* **1.2.1.6.** *System shall provide a searching mechanism by the categories of the posts.*
* **1.2.1.7.** *System shall provide a search history for the users.*
</details>

<details>
<summary><strong>1.2.2. Recommendation</strong></summary>

* **1.2.2.1.** *The system should give recommendations to doctor:*
  * **1.2.2.1.1** *Recommended posts should be relevant to the doctoral field*
  * **1.2.2.1.2.** *Recommended posts should be relevant to recently replied post tags by this doctor.*

* **1.2.2.2.** *The system should give recommendations to user:*
  * **1.2.2.2.1.** *Recommended posts should be relevant to recently viewed and created post categories by this user.*
  * **1.2.2.2.2.** *The system shall recommend posts from followed users or doctors.*
  * **1.2.2.2.3.** *The system shall recommend top posts from the categories.*
</details>


<details>
<summary><strong>1.2.3. Chatbot</strong></summary>

* **1.2.4.1.** *Chatbot shall understand the general topic of the message.*

* **1.2.4.2.** *Chatbot shall lead to the most relevant page related to the questions of users.*

* **1.2.4.3.** *Chatbot shall be available in the language that is used in the overall app.*

* **1.2.4.4.** *Chatbot shall not produce wrong information, which means the chatbot should not lead users to non-relevant pages.*

* **1.2.4.5.** *Chatbot shall understand the context even if the message is too complex.*

* **1.2.4.6.** *Chatbot shall record statistics of users' interactions with the chatbot in order to improve the chatbot performance.*

</details>

<details>
<summary><strong>1.2.4. Notification</strong></summary>

* **1.2.5.1.** *The system should give users and doctors the option to enable/disable the notification system for themselves.*

* **1.2.5.2.** *The system should send a notification to the user/doctor when new post created with followed tags.*

* **1.2.5.3.** *The system should have a notification settings about created, replied and followed posts.*
  * **1.2.5.3.1.** *Notification settings should include notify only a doctor replied and notify when any person replied conditions.*
  * **1.2.5.3.2.** *Notification settings should have a option about stop getting notifications from that post*

* **1.2.5.4.** *The system shall send a notification when a user reports an inappropriate post*

</details>

<details>
<summary><strong>1.2.5. Forum</strong></summary>

* **1.2.5.1.** *The system shall show the number of upvotes given to a post or comment at the lower right corner of every post or comment.*

* **1.2.5.2.** *The system shall show the number of comments made to a post or comment at the lower right corner of every post or comment.*

* **1.2.5.3.** *The system shall show the category of a post at the lower-left corner of every post.*

* **1.2.5.4.** *The system shall recommend posts from followed doctors or users or top liked posts.*

* **1.2.5.5.** *The system shall delete the whole discussion thread if the main post is deleted.*

* **1.2.5.6.** *The system shall indicate as [deleted] if a comment is deleted.*

* **1.2.5.7.** *The system shall not delete linked comments of a deleted comment.*

* **1.2.5.8.** *The system shall highlight doctors' comments on posts and display doctors' comments as top comments.*

* **1.2.5.9.** *The system shall provide categories related to healthcare to users.*

* **1.2.5.10.** *The system shall display the top posts of the current category.*

</details>

<details>
<summary><strong>1.2.6. Admin Features</strong></summary>

* **1.2.6.1.** *Admins shall be able to see reported posts and comments.*

* **1.2.6.2.** *Admins shall be able to ban users from the system temporarily or permanently.*

* **1.2.6.3.** *Admins shall be able to delete posts and comments.*

* **1.2.6.4.** *Admins shall be able to see registeration requests from doctors.*

* **1.2.6.5.** *Admins shall be able to accept registeration requests from doctors.*

</details>

</ul>

</ul>


## 2.Non-Functional Requirements

<ul>

<details>
<summary><strong>2.1 Reliability Requirements </strong></summary>

* **2.1.1.** *The system shall always run up to 158.000 users.*
* **2.1.2.** *The system shall be portable for website and application.*


</details>
<details>
<summary><strong>2.2 Availability and Accessibility Requirements </strong></summary>

* **2.1.1.** *The system language shall be English. *
* **2.1.2.** *The system shall have a native Android application and web application available in Chrome and Firefox.*
* **2.1.3.** *The system shall provide the same features both in web and android applications.*

</details>

<details>
<summary><strong>2.3 Security </strong></summary>

* **2.3.1.** *The system should prevent various cyber attacks by providing SSL certificate to its users (HTTPS).*
* **2.3.2.** *The system should perform input validation properly wherever input is received such as forms, chatbot etc.*
* **2.3.3.** *The system should provide an access control policy such that users cannot act outside of their intended permission.*
* **2.3.4.** *The system should use two-factor or multi-factor authentication for users trying to log into their accounts.*
* **2.3.5.** *The system must properly implement security configurations and perform any necessary hardening.*
* **2.3.6.** *The system must ensure an ongoing plan for monitoring, triaging, and applying updates or configuration changes for the lifetime of the application.

</details>


<details>
<summary><strong>2.4 Standards</strong></summary>

* **2.4.1.** *The annotations should be compliant with the [W3C Web Annotation Data Model.](https://www.w3.org/TR/annotation-model/)*

<!---

  * **2.1.1.** *temp*
  * **2.1.2.** *temp*
  * **2.1.3.** *temp*
 * **2.2 temp.**
  * **2.2.1.** *temp*

-->


</details>

<details>
<summary><strong>2.5. Legal Requirements </strong></summary>

* **2.5.1** *The system should contain a comprehensive, clear, and accessible privacy policy.*
  * **2.5.1.1.** *The system shall comply with the Law on the Protection of Personal Data No. 6698 (KVKK).*
<!--
  * **2.5.1.2.** *temp*
* **2.6.2 temp.**
  * **2.6.2.1.** *temp*
 -->


</details>

</ul>



