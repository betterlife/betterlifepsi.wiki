* Purchase order
 * Filter
    * Order date
    * Supplier.name
    * Amount
    * Status.display
 * Search
    * Supplier.name
    * Status.display
    * Remark

* Receiving
  * Filter
    * Date
    * Status.display
    * Amount
    * Supplier.name
  * Search
    * Status.display
    * Supplier.name
    * Remark

* Supplier
  * Filter
    * can_mixed_whole_sale
  * Search
    * Code
    * Name
    * Remark
    * QQ
    * Email
    * Contact
    * Website
    * whole_sale_req

* Sales Order
  * Filter
    * Order Date
    * Remark
    * Logistic amount
    * Actual amount
    * Discount amount
    * Customer name
  * Search
    * Customer name
    * Customer email
    * Customer address
    * Customer join channel 
    * Customer level
    * Remark

* Shipping
  * Filter
    * Date
    * Total amount
  * Search
    * Status.display

* Customer
  * Filter
    * Total spend
    * customer age
  * Search
    * Name
    * Telephone
    * Email
    * Address
    * Join Channel name
    * Level name

* Operation advice
  * Filter
    * Available inventory
    * On road inventory
    * Week profit
    * Advice (not null)
  * Search
    * Supplier.name
    * Advice(String)

* Expense
  * Filter
    * Date
    * Amount
    * Status.display
    * Category.display
  * Search
    * Status.display
    * Category.display

* Incoming
  * Filter
    * Date
    * Amount
    * Status.display
    * Category.display
  * Search
    * Status.display
    * Category.display

* Product
  * Filter
    * Code
    * Supplier.name
    * Name
    * Category.name
    * Category.code
    * Purchase price
    * Retail price
    * Available inventory
    * In transient inventory
  * Search
		* Code
		* Name
		* Supplier.name
		* Category.name
		* Distinct feature

* Product category
	* Filter
		* Code
		* Name
		* Parent code
		* Parent name
	* Search
		* Code
		* Name
		* Parent code
		* Parent name

* Inventory transaction
	* Filter
		* Date
		* Amount
	* Search
		* Type.display
		* Remark

* User
	* Filter
		* Active status
	* Search
		* Login
		* Display name
		* Email

* Role
	* Filter
		* None
	* Search
		* Name
		* Description

* Enum Value
	* Filter
		* Code
		* Display
		* Type.display
	* Search
		* Code
		* Display
		* Type.code
		* Type.display