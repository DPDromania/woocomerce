v3.3.16
Block checkout with "Use city dropdown": after switching from Romania to another country (e.g. Germany), the city typed by the customer is saved with the order again. The city field was replaced with a new text field that WooCommerce did not know about, so the city never reached the order and the "City" label disappeared. The "City" label is also kept when the county is changed more than once.

v3.3.15
New Advanced setting "Show the offices map only for DPD services" (off by default): when checked, the checkout offices map is shown only while a DPD RO shipping service is selected, and a selected office/locker is cleared when the customer switches to another shipping method. Leave it off if you deliver to DPD lockers with other shipping methods (e.g. Flat rate).
Offices map follows the typed city and postcode when the city dropdown is off: the map is centred on the typed city when the city lookup finds no match (it was sent as "undefined"), and Block checkout moves the map when the city is typed.
The postcode typed by the customer is no longer cleared (or replaced with the city's main postcode) when the field loses focus; postcodes missing from the DPD city list, e.g. 110171, were emptied.

v3.3.14
Fixed DPD shipping services not loading on 3.3.12 - 3.3.13: from the day after the update the daily API cache folder could not be created (WordPress refuses folder paths containing "../"), so every DPD API request returned nothing.
Orders with a DPD locker/office no longer ask for address validation in "Create shipment": the modal shows the pickup point (with "Change office") instead. Block checkout orders are now stored as pickup orders with the locker id and name; orders placed before this version are recognised too.

v3.3.13
Selecting a DPD locker/office no longer overwrites the address fields with the pickup point address. The address stays the customer's own (so the billing address is correct, also with "Use same address for billing"); the pickup point is kept in the DPD pickup fields and used for the shipping price and the AWB. Editing the street address no longer clears the selected pickup point. Fixed the pickup point name and type being sent to the server empty, or from the previously selected point, when a locker/office was selected.

v3.3.12
Security: the DPD API request log no longer contains the account credentials and is disabled by default (enable it from Advanced settings > Debug log; entries go to WooCommerce > Status > Logs, source "dpdro"). The plain-text wp-content/dpdro/logs.json written by earlier versions is deleted automatically. The cache folder is now protected (index.php + .htaccess) and cache older than today is removed daily. Recommended after updating: change the DPD account password.

v3.3.11
DPDBox tax rate for service 2212 (DPD REGIONAL CEE) now applies to all destination countries, not only Hungary.

v3.3.10
Fixed blocks checkout writing the internal "-1" sentinel into the postcode field after selecting a county for non-RO countries (e.g. Hungary).

v3.3.9
Use default-zone (000000001) DPDBox rate for HU shipments via service 2212 when a pickup point is selected.

v3.2.26
Enabled update from github.
