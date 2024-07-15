FORMAT: 1A
Demo Host : https://demo.beone.com.sa/api/v1
<br>
REPO : [https://github.com/khalidbeone/Beone-Express-API](https://github.com/khalidbeone/Beone-Express-API)
<br>
Online Documentation : [https://beoneexpress.docs.apiary.io/#](https://beoneexpress.docs.apiary.io/#)
# Beone Express

Be One Express is an experienced logistics service provider 
based in the Kingdom of Saudi Arabia Be One Express is large enough 
to handle all your specialized needs in specialized services. 
We treat both customers, and partners equally, fairness, and respect. 
Be One Express constantly It invests in the latest technology, 
making it efficient We offer our valued customers more than one available worker. 
We act honestly and kindly. We respect each other, 
our community and our work Financial services at all.

## API 
<hr>

An application program interface (API) is a set of routines, protocols, and tools for building software applications. Basically, an API specifies how software components should interact. Additionally, APIs are used when programming graphical user interface (GUI) components interact. A good API makes it easier to develop a program by providing all the building blocks. A programmer then puts the blocks together

In orders tracking API, we provide a canon of accepted literary texts to the patron to ease their development process and allow simple integration with our system.

This document will help you understand the theory of using be-oneAPI integration along with the help of questions in your mind, you will directly find the answers below along with the error handling


## Lastmile API
<hr>
In Lastmile application we would like to dicuss in details all the parameters requirements and specifications
in the following table view for each collection level.

You do the authintication throw <strong>Secret Key & Account Number </strong> that has been sent earlier
<ul>
    <li>Create Order</li>
    <li>Track Order</li>
    <li>Cancel Order</li>
</ul>

## FulFillment API
<hr>

Coming Soon ... 



## Lastmile Collection [/]
<hr>
###  Parameter Specifications 
Following table contains the types of parameters pertaining to the API. 
You can find not just the parameter type but also their purpose here. 
And in later sections you will be able to gather.
<table>
  <tr>
    <th>Parametrs</th>
    <th>Type & Size</th>
    <th>Description</th>
    <th>Mandatory</th>
    <th>Error Codes</th>
  </tr>
  <tr>
      <td>account_no</td>
      <td>Char(20)</td>
      <td>Your shared account number</td>
      <td>Yes</td>
      <td>422</td>
  </tr>
    <tr>
      <td>secret_key</td>
      <td>Varchar(50)</td>
      <td>Your shared secret key</td>
      <td>Yes</td>
      <td>422</td>
  </tr>
  <tr>
      <td>payment_mode</td>
      <td>String</td>
      <td>CC for cash/ COD for Cash on Delivery</td>
      <td>Yes</td>
      <td>422</td>
  </tr>
  <tr>
      <td>reference_no</td>
      <td>Char(20)</td>
      <td>Reference number of the order</td>
      <td>Yes</td>
      <td>422</td>
  </tr>
  <tr>
      <td>second_reference_no</td>
      <td>Char(20)</td>
      <td>Second reference number of the order</td>
      <td>No</td>
      <td></td>
  </tr>
  <tr>
      <td>origin_city</td>
      <td>Varchar(255)</td>
      <td>City of the origin of the order</td>
      <td>Yes</td>
      <td>422</td>
  </tr>
  <tr>
      <td>pieces</td>
      <td>Int</td>
      <td>Number of pieces in the order</td>
      <td>Yes</td>
      <td>422</td>
  </tr>
  <tr>
      <td>destination_city</td>
      <td>Varchar(50)</td>
      <td>City of destination of the order</td>
      <td>Yes</td>
      <td>422</td>
  </tr>
  <tr>
      <td>weight</td>
      <td>Float (10, 2)</td>
      <td>Killograms</td>
      <td>Yes</td>
      <td>422</td>
  </tr>
  <tr>
      <td>sender_name</td>
      <td>Varchar (50)</td>
      <td>Sender’s name</td>
      <td>Yes</td>
      <td>422</td>
  </tr>
  <tr>
      <td>sender_address</td>
      <td> Text</td>
      <td>Sender’s Address</td>
      <td>Yes</td>
      <td>422</td>
  </tr>
  <tr>
      <td>sender_phone</td>
      <td>Varchar (50)</td>
      <td>Reference id</td>
      <td>Yes</td>
      <td>422</td>
  </tr>
  <tr>
      <td>sender_email</td>
      <td>Varchar (150)</td>
      <td>Sender Email </td>
      <td>Yes</td>
      <td>422</td>
  </tr>
  <tr>
      <td>receiver_name</td>
      <td>Varchar (150)</td>
      <td> Reciever Name</td>
      <td>Yes</td>
      <td>422</td>
  </tr>
  <tr>
      <td>receiver_address</td>
      <td>Varchar (250)</td>
      <td>Reciever Address to ship</td>
      <td>Yes</td>
      <td>422</td>
  </tr>
  <tr>
      <td>receiver_phone</td>
      <td>Varchar (25)</td>
      <td>Receiver phone</td>
      <td>Yes</td>
      <td>422</td>
  </tr>
  <tr>
      <td>receiver_email</td>
      <td>Varchar (100)</td>
      <td>Receiver Email</td>
      <td>No</td>
      <td></td>
  </tr>
  <tr>
      <td>cod_amount</td>
      <td>Int</td>
      <td>Cash on delivery amount</td>
      <td>No</td>
      <td></td>
  </tr>
  <tr>
      <td>description</td>
      <td>Varchar (30)</td>
      <td>Description of the package</td>
      <td>No</td>
      <td></td>
  </tr>

</table>

### Create Order [POST/orderCreate]

This API guide will be used for creating order in BEONE system to collect shipment data values for clients. 
<strong>URL: beone.com.sa/api/v1/orderCreate</strong>

+ Request (application/json)

        {
            "account_no":"ChangeXXXXXXX",
            "secret_key":"ChangeXXXXXXX",
            "payment_mode":"CC",
            "cod_amount":"100",
            "reference_no":"123m1252",
            "origin_city":1,
            "pieces":1,
            "destination_city":2,
            "weight":"1",
            "sender_name":"Test Sender",
            "sender_address":"شارع test، الحي test ،, Riyadh, Saudi Arabia",
            "sender_phone":"12",
            "sender_email":"email@email.com",
            "receiver_name":"Test Receiver",
            "receiver_address":"شارع test، الحي test ،, Riyadh, Saudi Arabia",
            "receiver_phone":"145"
        }

+ Response 200 (application/json)

    
    + Body

           {
            "message": "User not found",
            "errors": []
            }
            
###  Track AWB/Order/Shipment [POST/orderTrack]

Track order API is used to track the shipment with the detailed status.
Three mandatory variables in JSON data must be requested for tracking an order detail
<table>
  <tr>
    <th> S.Id</th>
    <th> Order Status </th>
    <th>Details</th>
  </tr>
  <tr>
      <td>1</td>
      <td>Order Booked</td>
      <td>Order Booked in LM system</td>
  </tr>  
    <tr>
      <td>3</td>
      <td>Pickup Completed /Scanned</td>
      <td>Pickup Completed /Scanned, Driver Name : Admin</td>
  </tr>     
    <tr>
      <td>4</td>
      <td>Received at Warehouse</td>
      <td>Received at Warehouse</td>
  </tr>     
    <tr>
      <td>5</td>
      <td>Shelved</td>
      <td>shipment Shelved atand shelve no is</td>
  </tr>     
    <tr>
      <td>5</td>
      <td>Shelved</td>
      <td>Shelved using warehouse management shelve no  XXX</td>
  </tr>     
    <tr>
      <td>7</td>
      <td>OFD/Dispatched</td>
      <td>OFD/Dispatched, Driver Name : XXXX</td>
  </tr>     
    <tr>
      <td>8</td>
      <td>Delivered</td>
      <td>shipmet delivered to ---- and receiver mobile no.is .</td>
  </tr>     

</table>

+ Request (application/json)

         {
            "account_no": "1001XXX",
            "secret_key": "XXXX",
            "orderNo" : "BEO1341413846" 
        }

+ Response 200 (application/json)

    + Headers
    
    + Body
    
        {
            "errorCode": "0",
            "Error_Message": "",
            "OrderNo": "BEO1341413846",
            "data": [
                {
                    "status_id": "1",
                    "Order_status": "Order Booked",
                    "Details": "Order Booked",
                    "Order_description": "",
                    "Created_date": "2024-05-22 12:17:54"
                }
            ]
        }
     

            
###  Cancel Order [POST/cancelBooked]

The method is used to cancel the booked shipment from the system for the specific account


+ Request (application/json)

         {
            "account_no": "1001XXX",
            "secret_key": "XXXX",
             "orderNo":"BEO1341413846"
         }

+ Response 200 (application/json)

    + Headers
    
    + Body

          {
              "errorCode":"0",
              "Error_Message":"",
              "Success":"Order is Successfuly Cancelled from the System",
              "OrderNo":"BEO1341413846"
          }