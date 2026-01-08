## 1. General settings

Head over to the general GravityForms settings page and click on the "OWC ZGW" tab. 
This section allows us to configure the general settings which apply to all our ZGW connected forms.

### 1.1 Organization

> [!IMPORTANT]  
> A RSIN number is required for Zaak creation requests.

![General settings example](https://github.com/OpenWebconcept/plugin-owc-gravityforms-zgw/blob/main/data/general-addon-settings.png)

### 1.2 Logging

Enable logging to keep track of errors during communication with the ZGW supplier(s).

- Logs are written daily to `owc-zgw-log{-date}.json` in the WordPress webroot directory
- A rotating file handler keeps up to 7 log files by default, deleting the oldest as needed
- You can alter the [log rotation with a filter](https://github.com/OpenWebconcept/plugin-owc-gravityforms-zgw/wiki/Hooks#logfile-rotation)


## 2. Form Settings

Visit the form settings page on one of your forms and scroll down to find a section titled "Zaaksysteem".
This section is used to connect a form with a particular "Zaaksysteem".

### 2.1 Step-by-step Configuration

1. Select a supplier: (e.g., Decos).
2. Choose how to configure supplier-specific settings:
   - Option A: Dynamically
     - Select a "Zaaktype"
     - Select an "Informatieobjecttype" related to the chosen "Zaaktype". (used for the submission PDF)
   - Option B: Manually
     - Enter the "Zaaktype" URL from the supplier’s catalog
     - Enter the "Informatieobjecttype" URL from the same catalog (used for the submission PDF)

✅ Once this configuration is complete, you can begin mapping form fields to ZGW fields via each field’s settings.

![Form settings example](https://github.com/OpenWebconcept/plugin-owc-gravityforms-zgw/blob/main/data/form-settings.png)

## 3. Configure a Form

Form field must be mapped to a ZGW field in order to be included in a “Zaak”.

### 3.1 Regular Fields (e.g., text, date)

Use the dropdown labeled "Zaaksysteem mapping" in the field settings to map the form field to a ZGW property.

- These fields are used to create the zaak and set "zaakeigenschappen" (case properties).
- At minimum, you must map one field to the ZGW field "omschrijving" (description).
- Other required fields will be auto-filled from plugin general and specific form settings.

Regular Field Mapping:

![Field mapping example](https://github.com/OpenWebconcept/plugin-owc-gravityforms-zgw/blob/main/data/field-mapping.png)

### 3.2 Upload Fields

1. Use "Zaaksysteem mapping" to map the field to "informatieobject"
2. Use the second dropdown "Document typen" to link a document type to the upload field

Upload Field Mapping:

![Uploads field mapping example](https://github.com/OpenWebconcept/plugin-owc-gravityforms-zgw/blob/main/data/uploads-field-mapping.png)

To add a document description to the uploaded file in the configured "Zaaksysteem", use the field as shown below.  
You can also include form values in the description by using the format `[field_id]`.

![Uploads field mapping example](https://github.com/OpenWebconcept/plugin-owc-gravityforms-zgw/blob/main/data/uploads-field-document-description.png)

### 3.3 Submission PDF

After a successful form submission, a PDF is generated using the Gravity PDF plugin.
This PDF contains the full submission and is automatically uploaded and attached to the corresponding zaak in the ZGW register.

> [!IMPORTANT]  
> For this to work, you must configure an "Informatieobjecttype" in the form settings and also configure a PDF, as shown in the image below.

![Gravity PDF settings example](https://github.com/OpenWebconcept/plugin-owc-gravityforms-zgw/blob/main/data/submission-pdf-addon-settings.png)