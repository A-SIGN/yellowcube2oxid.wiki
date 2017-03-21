# Yellowcube2oxid

The repository contains 3 modules, which are required for the correct transmission to the Yellowcube system.

## asign_invoicepdf

Gernerate all pdf documents (invoice, deliver, ... etc) and passes them for shipment.

## asign_ycaddfields_international

If a shop wants to send orders internationally this module is needed to add additional fields to article, 
user and order data tables and admin interfaces. 
Without this module international shipping will not generate appropriate PDF documents.

## asign_yellowcube

Integrates SOAP based Yellowcube API. Handle order and transfers it to the Yellowcube system.

# Installation

1. Create a directory and clone the repository with:
`$ git clone git@github.com:A-SIGN/yellowcube2oxid.git`

2. Copy the content in the shop modules directory:
`$ cp -r ./asign [shop_dir]/modules/asign`

3. Login in your shop backend www.your-shop-is-awesome.com/admin with your Login Creditails.

4. Check the modules menu point under Extensions / Modules.
* Disable **Invoice PDF** (OXID Default Module)
* Enable **A-Sign GmbH Invoice PDF**
* (Optional) Enable **A-Sign GmbH Additional Fields for YC international shipping**
* Enable **A-Sign GmbH Yellowcube**

5. Setup is completed now. Please go to the **A-Sign GmbH Yellowcube** Modul into the Tab Settings.

6. Copy the cert file in the [shop_dir]/cert/cert.pem folder.