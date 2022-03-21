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


## Functional Requirements

### 1. User Requirements

<ul>

<details>
<summary><strong>1.1. General User Requirements</strong></summary>

<ul>
<details>

<summary><strong>1.1.1. Authentication</strong></summary>

* **1.1.1.1. Sign Up**

  * **1.1.1.1.1** *Users should use their official name, surname and date of birth.*
  * **1.1.1.1.2** *Users should share identity information for verification.*
  * **1.1.1.1.3** *Users should register with their email accounts and phone numbers.*
  * **1.1.1.1.4** *Verification codes should be sent to the email accounts and phone numbers.*
  * **1.1.1.1.5** *Users should set secure password.* 

* **1.1.1.2. Sign In**

  * **1.1.1.2.1** *Users should use their phone numbers and passwords to sign in to application.*
  * **1.1.1.2.1** *Users should be able to reset their passwords when they forgot.*

</details>

<details>
<summary><strong>1.1.2. Communication / Messaging</strong></summary>

* **1.1.2.1 Forum**

  * **1.1.2.1.1** *A User shall be able to post text, images, and videos related to medical issues.*
  * **1.1.2.1.2** *A User shall be able to comment other users post and discuss with each other.*
  * **1.1.2.1.3** *A User shall be able to ask questions to doctors publicly.*
  * **1.1.2.1.4** *A User shall be able to share location in their post.*
  * **1.1.2.1.5** *A User shall be able to read a post shared by another user.*
  * **1.1.2.1.6** *A User should be able to rate a comment out of 10.*
  * **1.1.2.1.7** *A User should be able to edit their posts.*
  * **1.1.2.1.7** *A User should be able to delete their posts.*
  * **1.1.2.1.8** *A User should be able to edit their comments.*
  * **1.1.2.1.9** *A User should be able to delete their comments.*

* **1.1.2.2 Chatting?**

  * **1.1.2.2.1** *A User should be able to communicate with other users*

* **1.1.2.3 Chat Bot**
  
  * **1.1.2.3.1** *A User shall be able to ask a question to the chatbot at any time.*
  * **1.1.2.3.2** *A User shall be able to ask pre-determined questions suggested by chat bot.*



</details>
<\ul>
</details>
<details>
<summary><strong>1.2. Doctor Requirements</strong></summary>

* **1.2.1**  *Doctors shall be able to verify their identities on the system.*

</details>
<details>
<summary><strong>1.3. Admin Requirements</strong></summary>

  * **1.3.1.** *Admins shall be able to monitor content and respond to the user-reported inappropriate posts.*
  * **1.3.2.** *Admins shall be able to ban users from the system.*
  * **1.3.3.** *Admins shall be able to remove a post from the system.*
       * **1.3.3.1** *Admins shall be able to send a message about the reason for removal to the user in message removing functionality.*
</details>
</ul>

### 2. System Requirements

<ul>

<details>
<summary><strong>2.1. Search</strong></summary>

* **2.1.1.** *The system should accept a list of keywords and return a list of posts whose header, semantic tags or descriptions contain any of the given keywords*

* **2.1.2.** *The system should provide a filtering mechanism by considering the semantic tags and radius of a given geolocation.*

</details>

<details>
<summary><strong>2.2. Recommendation</strong></summary>

* **2.2.1.** *The system should give recommendations to doctor:*
  * **2.2.1.1.** *Recommended posts should be relevant to the doctoral field*
  * **2.2.1.2.** *Recommended posts should be relevant to recently replied post tags by this doctor.*

* **2.2.2.** *The system should give recommendations to user:*
  * **2.2.2.1.** *Recommended posts should be relevant to recently viewed and created post tags by this user.*
</details>

<details>
<summary><strong>2.3. Security</strong></summary>

* **2.3.1.** *The system should prevent various cyber attacks by providing SSL certificate to its users (HTTPS).*

* **2.3.2.** *The system should perform input validation properly wherever input is received such as forms, chatbot etc.*
* **2.3.3.** *The system should provide an access control policy such that users cannot act outside of their intended permission.*
* **2.3.4.** *The system should use two-factor or multi-factor authentication for users trying to log into their accounts.*
* **2.3.5.** *The system must properly implement security configurations and perform any necessary hardening.*
* **2.3.6.** *The system must ensure an ongoing plan for monitoring, triaging, and applying updates or configuration changes for the lifetime of the application.*

</details>

<details>
<summary><strong>2.4. Chatbot</strong></summary>

* **2.4.1.** *Chatbot shall understand the general topic of the message.*

* **2.4.2.** *Chatbot shall lead to the most relevant page.*

* **2.4.3.** *Chatbot shall be available in the language that is used in the overall app.*

* **2.4.4.** *Chatbot shall not produce a wrong information.*

* **2.4.5.** *Chatbot shall understand the context even if the message is too complex.*

* **2.4.6.** *Chatbot shall be easy to use.*

* **2.4.7.** *Chatbot shall record some statistics in order to improve the chatbot performance.*

* **2.4.8.** *Chatbot shall ask right questions in order to lead the user to be more understandable.*

</details>

<details>
<summary><strong>2.5. Notification</strong></summary>

* **2.5.1.** *The system should give users and doctors the option to enable/disable the notification system for themselves.*

* **2.5.2.** *The system should send a notification to the user/doctor when new post created with followed tags.*

* **2.5.3.** *The system should have a notification settings about created, replied and followed posts.*
  * **2.5.3.1.** *Notification settings should include notify only a doctor replied and notify when any person replied conditions.*
  * **2.5.3.2.** *Notification settings should have a option about stop getting notifications from that post*

* **2.5.4.** *The system shall send a notification when a user reports an inappropriate post*

</details>
</ul>

## Non-Functional Requirements

<ul>

<details>
<summary><strong>1. Reliability Requirements(Subject to Further Discussion) </strong></summary>


</details>

<details>
<summary><strong>2. Accessibility Requirements(Subject to Further Discussion) </strong></summary>



</details>

<details>
<summary><strong>3. Security Requirements(Subject to Further Discussion) </strong></summary>


 
</details>

<details>
<summary><strong>4. Standards</strong></summary>

* **4.1.** *The annotations should be compliant with the [W3C Web Annotation Data Model.](https://www.w3.org/TR/annotation-model/)*

<!---

  * **2.1.1.** *temp*
  * **2.1.2.** *temp*
  * **2.1.3.** *temp*
 * **2.2 temp.**
  * **2.2.1.** *temp*

-->


</details>

<details>
<summary><strong>5. Legal Requirements </strong></summary>

* **5.1:** *The system should contain a comprehensive, clear, and accessible privacy policy.*
  * **5.1.1.** *The system shall comply with the Law on the Protection of Personal Data No. 6698 (KVKK).*
<!--
  * **5.1.2.** *temp*
* **6.2 temp.**
  * **6.2.1.** *temp*
 -->


</details>

</ul>



