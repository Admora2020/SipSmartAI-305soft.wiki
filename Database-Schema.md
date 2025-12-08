## Database Schema

## Purpose

Detail the structure of the Firestore database used in the app.

## Database Diagram

<img width="708" height="1060" alt="image" src="https://github.com/user-attachments/assets/0c64c44a-645a-45c4-a330-3d454bdf0625" />

<html>
<body>
<!--StartFragment--><h2 data-start="371" data-end="399">Collections and Documents</h2>
<hr data-start="401" data-end="404">
<h3 data-start="406" data-end="432"><strong data-start="410" data-end="432"><code data-start="412" data-end="419">users</code> Collection</strong></h3>
<p data-start="434" data-end="531">Stores user account information. Each document ID matches the user’s Firebase Authentication UID.</p>
<p data-start="533" data-end="544"><strong data-start="533" data-end="544">Fields:</strong></p>
<div class="TyagGW_tableContainer"><div tabindex="-1" class="group TyagGW_tableWrapper flex w-fit flex-col-reverse">
Field Name | Type | Description
-- | -- | --
email | String | User’s email address.
display_name | String | User’s chosen display name.
created_time | Timestamp | When the user account was created.
photo_url | String | Optional profile photo URL.
uid | String | Same as document ID — unique user identifier.

</div></div>
<!--EndFragment-->
</body>
</html>


