# Functional Requirements
* As a tutor, I want to update my profile so that everyone can get my updated information.
  * After updating the full profile, tutor submits it for verification.
  * Admin reviews profile update by verifying the documents submitted.
    * If updated information is consistent with submitted documents, admin accepts profile update request. The profile gets updated.
    * If updated information is not consistent with submitted documents, admin rejects the profile the profile update request.
  * If there’s a failure due to lost server connection, display message “Server connection lost”
* As a tutor, I want to search for tuition so that I can get the desired tuition based on subjects, location and other criteria.
  * Tuition offers are displayed based on selected criteria.
  * If selected criteria do not match with any existing tuition offers, display message “No tuition available".
  * Prompt to modify selected criteria.
* As a tutor, I want to pay service fee.
  * Tuition offer is confirmed for the tutor.
  * Tutor pays the service fee by bKash, Rocket or Nagad.
  * If payment is successful, display message “Payment successful”. And provide tutor with the contact address of the guardian.
  * If payment is not successful, display message” Payment is not successful. Try again later”.
* As a tutor, I want to request for tuition so that I can get a tuition according to my choice.
  * Tuition offer requirements must match with the tutor.
  * If request is successful, display message “Successfully applied”.
  * If tutor wants to apply for a tuition but that tuition has been assigned to another tutor or tuition offer has been deleted, display message “ Sorry, tuition is not available”.
* As a tutor, I want to cancel tuition request so that I can do other work.
  * Tuition request of the tutor is cancelled successfully.
  * If the cancellation is done within 7 days of confirming the service fee payment, the fee will be refunded.
  * If there is a failure due to lost server connection, display message “Server connection is lost”.
* As a tutor, I want to rate and review my tuition experience.
  * The feedback will be taken without any error and tutor will be redirected to home page.
  * The admin will review the feedback.
      * The feedback will be accepted and posted on the platform.
      * The feedback will be rejected if it violates the terms and conditions of the system, and the tutor will be informed about it through notification and email.
  * If the review system is unavailable then the tutor will be informed with the message “Review system is temporarily unavailable. Try again later”.
* As a guardian, I want to search for tutors according to my requirements.
  * Display tutors’ list based on criteria, if available.
  * Display message “no such tuition found” if there is no tuition based on criteria.
  * If there is a failure due to lost server connection, display message “Server connection is lost”.
* As a guardian, I want to request for tutors so that I can get my desired tutor.
  * The guardian will request for a tutor manually by filling up a form with required information.
      * If all the required fields of information are filled up, the form can be submitted and the guardian will be redirected to home page.
      * If some information is missing, a message will be displayed “Please fill out all required fields”.
  * The admin will review the submitted form.
      * If all information is relevant, the request will be posted in the platform.
      * If there is any irrelevant information, the request will be rejected and the guardian will be informed about it through notification and email.
* As a guardian, I want to view the number of tutors who are interested in my tuition offer.
  * The guardian will go to their tuition offer section
  * If there is one or more tuition offers in the tuition offer section, then the guardian can choose a tuition offer they posted to see the number of interested tutors.
  * If there is no tuition offer there, Display message “No tuition offers at this moment”.
* As a guardian, I want to cancel a tuition request.
  * Tuition request is cancelled successfully.
  * If the cancellation is done within 7 days of confirming the service fee payment, the fee will be refunded.
  * If there is a failure due to lost server connection, display message “Server connection is lost”.
* As a guardian, I want to rate and review a tutor based on his/her performance.
  * The guardian will be able to rate the tutor and the rating will be posted on the tutor’s public profile.
  * If any case of unusual review-spamming is detected, the rating will be rejected.
  * If the review system is unavailable then display message "Review system is temporarily unavailable. Try again later".
* As an admin, I want to verify a tutor's profile so that I can prevent fraud tutors from registering.
  * An admin will verify the profile information of a tutor and if the NID, Student ID and educational credentials are correct, the tutor will be verified.
  * If the NID, Student ID or educational credentials are incorrect, the tutor will be asked to give correct information.
* As an admin, I want to review applications so that I can verify the tutor’s qualifications.
  * If the information provided by the tutor matches guardian requirements and the profile of the teacher is up-to-date, the admin will approve it and send a message saying, “Your application is approved."
  * The admin will reject the application if the tutor’s qualifications do not match the guardian's requirements and send a message saying, "Your application is not approved. Please apply according to your qualifications and update your profile properly."
* As an admin, I want to cancel requests based on the responses of tutors and guardians.
  * The admin will review the tuition cancellation request-
    * If the tutor hasn’t paid the service fee yet and wants to cancel the tuition, the admin will review the cancellation request. If the request is valid, the admin will approve it and send a message "Your application is canceled" and send a message to the guardian "The tutor cancels the offer".
    * If the tutor pays the service fee and wants to cancel the tuition within seven days of confirming the service fee, The admin will approve it and refund the fees.  
  * The admin will review the tutor cancellation request-
    * If the guardian wants to cancel the tuition request that is requested by any tutor, The admin will approve the cancellation request and send messages to the tutor, “Your requested tuition is not available" and send a message to the guardian-"Your tuition request is canceled". If the tutor has already paid the service fees, the admin will refund the fees. 
* As an admin, I want to remove a user based on the provided information or reported incidents so that I can prevent fraud.
  * The admin will review the report and remove the users if the reported incident violated the rules and guidelines, and send an email to the users saying, "You are removed from the system."
* As an admin, I want to post tuition on behalf of guardian's requirements so that guardians can easily find the desired tutors.
  * If any guardian is not aware of the system of posting tuition requests, they can contact the admin via phone, The admin will record all the information, post it, and send a message to the guardian-
  "Successfully posted." 
  * Display the message "Please fill up all the points" if the admin has not enough information to post the tuition request.

# Non Functional Requirements
* The response time of the system should be less than 1 second.
* System should be able to handle a minimum 1000 concurrent users.
* OTP (One Time Password) will be used for verification. The authentication time period should be 30 seconds.
* System will impose minimum password lengths following a standard password strategy
* System must be available 24hrs a day. For maintenance purposes, it will be offline from 3:01 am to 3:30 am. 
* System should have a data backup mechanism.
* System should be responsive for all device and platforms.
* Search function should show results within 200ms.
* System should have an optimized website to improve its visibility and search engine rankings, increasing the chances of attracting users.
* System should have a secure online based payment system.
* System should provide numerical scale or rating scale like stars to complete review* 