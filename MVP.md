MVP Features:
* Vehikl Member can log item “transactions” (taking/returning an item)
* Admin can view a list of items and their current possessors
* Admin can search for a particular item/Vehikl Member
* Admin can view the history of “transactions” (for both an item and a Vehikl Member)

| Page           | User                  | Admin                        |
|----------------|-----------------------|------------------------------|
| Inventory List | Read, Borrow          | CUD, filter by Vehikl member |
| Inventory Item | Read, Borrow, Release | UD, view borrowing history   |
| My Parts       | Read, Release         |                              |

Post-MVP Fetaures:
* Vehikl Member can scan a QR code on an item to log a “transaction”
* Vehikl Member would be restricted to take only a certain number of items of each category (only 1 chair)
* Admin can “depart” a Vehikl Member (releasing all of the items in member’s possession)
* Admin can view a weekly digest of all “transactions”

Tech specifications:
* Flutter & Firebase
* Start with Web and expand to an Android/iOS app
* Google Auth that only allows Vehikl accounts
* Implementation of the Vehikl design system