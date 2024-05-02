This document describes the basic features of the Spare Parts app. 

# User Guide

## Signing in

Please use your `j.doe@vehikl.com` Google account when signing in.

## Item management

On the home page you will see 3 panels: Available Items, Borrowed Items and Borrowing Requests

<img width="1624" alt="Screenshot 2024-01-08 at 5 01 49 PM" src="https://github.com/vehikl/spare-parts/assets/25109066/314a55bd-23f9-4add-8ae9-2bd35bb7bb36">

- "Inventory" describes the items that are available to be borrowed
- "Borrowed Items" describe the items that you currently have in your posession
- "Borrowing Requests" describe outstanding and completed borrowing requests, this section is discussed [later in this document](#borrowing-requests)

### Borrowing an item

If you wish to borrow an item from the "Inventory" list:
1. Click on ⋮ beside the item
2. Select "Borrow"

https://github.com/vehikl/spare-parts/assets/25109066/6621b4d8-915f-4e4c-be1d-d1ff03d37b45

This will assign you as the current borrower of this item and you'll be able to see the item in your "Borrowed Items" list.

If after borrowing an item you are presented with a confirmation dialog, that means that you are not able to borrow the item at this time and you can submit a borrowing request instead. More info on borrowing requests can be found [here](#borrowing-requests).

### Releasing an item

If you wish to return an item that you have previously borrowed:
1. Click on ⋮ beside the item
2. Select "Release"

https://github.com/vehikl/spare-parts/assets/25109066/fbe1f889-f29f-4d19-a433-b315c940be06

This will unassign you as the current borrower of this item and it will be removed from your "Borrowed Items" list.

## Scanning a QR code (Android/iOS only)

If you have an item with a QR code and would like to find it in the app, you can scan the QR code from the app:
1. Click the QR code icon at the top right of the screen
2. Aim at the QR code with your camera
3. The app will open the appropriate item's page

## Creating an item

In order to add a new item into the system, click the "+" button at the bottom of the screen and fill out all the required fields.

<img width="530" alt="image" src="https://github.com/vehikl/spare-parts/assets/25109066/0587bd6f-fea8-46ec-927a-5e3b0a660955">

<details>
  <summary>Note: You can autogenerate the item's name by clicking a button on the right hand side of the field</summary>
  
  https://github.com/vehikl/spare-parts/assets/25109066/c7b81774-2f66-452c-aca2-054f6755ed93

</details>

<details>
  <summary>Note: Picking different types might produce different fields</summary>

  <img width="532" alt="image" src="https://github.com/vehikl/spare-parts/assets/25109066/482a7d72-c76a-4bba-aeb0-45e2c34d90fc">
</details>

## Borrowing requests

Admins might create borrowing rules for your workspace (ex. no more than 2 chairs, no more than 1 monitor). If you try to break the borrowing rule (ex. borrowing a 3rd chair or a 2nd monitor), the app will prompt you to submit a borrowing request. 

https://github.com/vehikl/spare-parts/assets/25109066/116391d5-7d3f-49d4-8ed2-d90ad6d9d3c2

After you submit a borrowing request an Admin will review the request and either approve or deny it:
- if the request is denied nothing happens
- if the request is approved, you will be assigned as the current borrower of the item and the item will appear in your "Borrowed Items" list

You can view your borrowing requests on the right side of the screen, where the top half represents your pending borrowing requests and the bottom half contains requests that have been already approved/denied.

<img width="494" alt="image" src="https://github.com/vehikl/spare-parts/assets/25109066/31ae48a1-8a4b-4de3-966b-61c03914f21f">

# Admin Guide

## User management

- how to add a new user

## Item management

- how to view the borrowing history
- how reassign an item to a different user

## Printing

- how to print an item
- how to print multiple items

## Borrowing requests

### Defining borrowing limitations

You can configure how many of each item type can be borrowed by each user "for free". If anyone exceeds the threshold, they would be required to submit a Borrowing request.

https://github.com/vehikl/spare-parts/assets/25109066/c603f0fa-72e2-4d8c-ae5b-6f370d736e16

### Reviewing

You can Approve or Deny a borrowing request:
- if the request is denied nothing happens
- if the request is approved, the user will be assigned as the current borrower of the item and the item will appear in their "Borrowed Items" list

https://github.com/vehikl/spare-parts/assets/25109066/a34cdd63-f954-45ea-a305-092e660b7fde