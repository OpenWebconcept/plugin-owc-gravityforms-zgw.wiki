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

Visit the form settings page on one of your forms and scroll down to find a section titled `zaaksysteem`.
This section is used to connect a form with a particular `zaaksysteem`.

### 2.1 Step-by-step Configuration

1. Select a supplier: (e.g., Decos).
2. Choose how to configure supplier-specific settings:
   - Option A: Dynamically
     - Select a `zaaktype`
     - Select an `informatieobjecttype` related to the chosen `zaaktype`. (used for the submission PDF)
   - Option B: Manually
     - Enter the `zaaktype` URL from the supplier’s catalog
     - Enter the `informatieobjecttype` URL from the same catalog (used for the submission PDF)

✅ Once this configuration is complete, you can begin mapping form fields to ZGW fields via each field’s settings.

![Form settings example](https://github.com/OpenWebconcept/plugin-owc-gravityforms-zgw/blob/main/data/form-settings.png)

### 2.2 Dummy authentication values

In ZGW implementations it is required to supply an identifying value for the initiating party when creating a `zaak`.  
This value can either be derived from an authenticated user session (e.g. DigiD or eHerkenning) or be supplied manually when no authentication has taken place.

This plugin allows overriding the default behaviour and supplying a static BSN or KVK value through the form settings:

- **BSN** is typically used for cases initiated by citizens (Natuurlijk personen)
- **KVK** is typically used for cases initiated by companies (Niet-natuurlijk personen)

These identifiers are used during `zaak` creation in the `initiator` field and are sent to the relevant ZGW components.

#### Override behaviour

When a dummy BSN or KVK value is configured in the form settings, **this value always takes precedence**, regardless of whether the submitter authenticated through DigiD, eHerkenning or any other identity provider.

## 3. Configure a Form

Form field must be mapped to a ZGW field in order to be included in a `zaak`.

### 3.1 Regular Fields (e.g., text, date)

Use the dropdown labeled "Zaaksysteem mapping" in the field settings to map the form field to a ZGW property.

- These fields are used to create the zaak and set `zaakeigenschappen` (case properties).
- At minimum, you must map one field to the ZGW field `omschrijving` (description).
- Other required fields will be auto-filled from plugin general and specific form settings.

Regular Field Mapping:

![Field mapping example](https://github.com/OpenWebconcept/plugin-owc-gravityforms-zgw/blob/main/data/field-mapping.png)

### 3.2 Upload Fields

1. Use `zaaksysteem` mapping to map the field to `informatieobject`
2. Use the second dropdown `documenttypen` to link a document type to the upload field

Upload Field Mapping:

![Uploads field mapping example](https://github.com/OpenWebconcept/plugin-owc-gravityforms-zgw/blob/main/data/uploads-field-mapping.png)

To add a document description to the uploaded file in the configured `zaaksysteem`, use the field as shown below.  
You can also include form values in the description by using the format `[field_id]`.

![Uploads field mapping example](https://github.com/OpenWebconcept/plugin-owc-gravityforms-zgw/blob/main/data/uploads-field-document-description.png)

### 3.3 Submission PDF

After a successful form submission, a PDF is generated using the Gravity PDF plugin.
This PDF contains the full submission and is automatically uploaded and attached to the corresponding zaak in the ZGW register.

> [!IMPORTANT]  
> For this to work, you must configure an `informatieobjecttype` in the form settings and also configure a PDF, as shown in the image below.

![Gravity PDF settings example](https://github.com/OpenWebconcept/plugin-owc-gravityforms-zgw/blob/main/data/submission-pdf-addon-settings.png)