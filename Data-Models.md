****Data models used in product 

##  **User-Verification**
Verify-User:{
"Contact-Number":"Number",
"OTP":""
}
##  **User-Information**
User-Info:{ "User-Name":"String",
 "Gender":"String",
"Age":"Integer",
"Interest":"String"
}
## **Package-Payment**
Payment:{
"Card-Holder-Name":"String",
"Card-Number":"String",
"Expiry-Date":"Date",
"CVV":"Number"
}
## **Producer-Details**
Producer-Details:{
"Login-Id":"String",
"Producer-Name":"String",
"Contact-Number":"Number",
"Address":"String",
"Bank-Account":"String",
"Tax-Info":"String"
}
## **Uploading-Details**
Uploading-Details:{
"Catalogue":{
"Title":"String",
"Category":"String",
"Synopsis":"String",
"Genre":"String",
"Language":"string",
"Release-Date":"Date",
"Image":"byte[]"
}
Cast&Crew:{
"Creator":"String"
"Crew":{
"Name"":"String",
"Role":"String"
}
"Cast":{
"Name":"String",
"Character":"String"
}
}
"Video-Asset":
{"Video-File":
{
"Video":"File"
}
"Caption":{
"Caption":"String",
"Language":"String"
}
"Trailer":{
"Trailer":"File"
}
}
"Availability":
{

}
## **Stakeholder**
* User
* Producer
* Advertiser
* Government

