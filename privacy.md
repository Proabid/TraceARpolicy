# TraceAR Privacy Policy

Last updated: 17 December 2026

## Who is responsible

TraceAR is a mixed-reality image tracing application for Meta Quest, published under the developer name Toti Studio. The person or legal entity responsible for its data processing is **Abdulbari Abdlbari, Sweden**. For privacy questions or deletion requests, contact **tracearcontact@gmail.com**.

## Data the app processes

- **Images you choose:** TraceAR reads images you explicitly select through the device's file picker and stores imported copies in its local app storage. It uses these images to display tracing references. Local device import does not upload images to Toti Studio. Optional browser transfer processes selected images temporarily as described below. Images and filenames are never sent to GameAnalytics.
- **Local preferences and recent images:** The app stores your measurement-unit preference and references to recently selected images on your device. It also stores which release notes you have seen, when a Pro offer was last displayed, active-use time since that offer, and whether you chose not to receive further automatic Pro reminders. These saved preferences support the interface and limit repeated prompts; the preference records themselves stay on your device. Separate usage events, including active-use duration and offer interactions, are described under Usage analytics.
- **Headset and controller tracking:** The app uses device-provided positions, orientations and controller inputs during use to place and manipulate images and menus. TraceAR does not maintain a tracking-history database or transmit tracking data to Toti Studio.
- **Passthrough:** Meta Quest provides the view of your surroundings used for mixed reality. TraceAR does not record or upload passthrough video to Toti Studio.
### Optional image transfer from another device

**Send from browser** lets you send selected PNG/JPG images from a phone, tablet or computer to your paired headset using [tracear.proabid.cloud/send](https://tracear.proabid.cloud/send). No TraceAR account is required. This feature is optional; local device import remains available.

Our Hostinger-hosted transfer service temporarily processes your selected image files, sanitized filenames, pairing code and short-lived transfer credentials. Image files are encrypted on temporary server disk; decryption keys and session metadata are held in process memory. Only the paired headset's transfer credentials authorize downloading them. The service queues uploads when needed and does not create a permanent image library or user-account database.

Each temporary image file is deleted and its decryption key discarded as soon as the headset confirms saving it. Closing or cancelling the connection removes remaining copies. Connections expire after ten minutes; periodic cleanup removes expired files, and service restart removes orphan encrypted files. Headset copies remain in My images until you delete them. The selected originals on your other device are not modified or deleted. If a connection is interrupted, temporary copies may remain until cancellation or expiry cleanup.

The service and hosting infrastructure process connection information such as the network IP address to route requests and limit abuse. Pairing secrets, image contents and filenames are not sent to usage analytics. If you have allowed usage statistics in TraceAR, counts of transfer starts, successfully imported images, completed batches and failed imports may be sent to GameAnalytics as feature-use events; these events do not include the image or its filename.

**Optional Google Drive import**, where available, asks you to sign in with Google and choose the files to share. TraceAR requests access to the selected files; it does not receive your Google password. The sign-in service temporarily processes the pairing code, authorization code, short-lived access token and selected file IDs in memory for up to ten minutes or until the session closes. The headset downloads selected images directly from Google. Drive originals are not modified or deleted. Cancel the session to stop importing; copies already saved on your headset remain. You can also remove TraceAR's Google authorization in your Google account permissions. Google handles its sign-in and file services under its own policies.

### Surface placement and spatial data

When you select **Point at surface**, TraceAR requests the headset's spatial-data permission. It uses device-provided environment depth/surface information, including a surface hit position, direction and confidence, to align your image with a wall, table or other detected surface. This information is processed locally during placement. TraceAR does not export room maps, retain a history of surface measurements, or send these measurements to Toti Studio or through custom analytics.

**Touch surface** uses the controller's position and orientation to place an image at the controller's front edge. It does not require the Point at surface spatial-data permission. The app also uses runtime spatial anchors to hold placed images in the room during use; TraceAR does not provide cross-session project or placement saving.

You can decline or revoke spatial-data permission in your headset settings. Free placement and Touch surface remain available. TraceAR does not use these features to record camera video or identify objects or people in your room. Meta controls the underlying device services and any environment data retained by those services.

### Meta Platform data: USER_ID and IAP

**TraceAR collects and processes user data received from Meta Platform services. This includes USER_ID and in-app purchase (IAP) data, even though Toti Studio does not operate a backend database of app users.**

- **USER_ID:** TraceAR receives the signed-in user's app-scoped Meta user ID through the Meta Platform SDK. It uses this identifier to associate the current session with the correct Meta account when checking app access and Pro ownership. The ID is kept in app memory during the session; TraceAR does not persist it in its own account database or transmit it to a Toti Studio server.
- **App entitlement:** TraceAR receives whether the signed-in user is entitled to access TraceAR, to verify legitimate app access.
- **IAP:** TraceAR receives purchase records for this app from Meta. Its purchase logic checks the product SKU (including `tracear_pro`), product type (durable purchase) and whether a matching purchase exists. It also processes the purchase response from Meta's checkout. This information is used to unlock Pro, restore an existing purchase and apply the appropriate image-size limit. It is not used for advertising or profiling.
- **Product information:** TraceAR retrieves the Pro product's localized price from Meta to display the purchase offer. The displayed price is product information, not payment-card information.
- **Storage and retention:** User-ID and ownership state are held in app memory during operation. TraceAR does not create a persistent purchase-history database. Meta's SDK-managed durable purchase cache may be read when online verification is unavailable; Meta manages that cache and its own transaction records. Starting the app again may retrieve account and ownership data from Meta again.

Meta processes payments. TraceAR does not receive payment-card numbers, card security codes or billing addresses through its purchase implementation.

## Usage analytics

Starting with version 1.2.1, TraceAR uses GameAnalytics to understand how the app is used and improve the experience. Earlier public versions without this integration do not send these GameAnalytics events.

- **Usage events:** app sessions and active-use duration; locking an image and entering drawing mode; reaching the Free image-size limit; viewing or dismissing Pro offers; opening or closing the Pro page; starting, cancelling or failing checkout; verifying or restoring Pro access; and browser-transfer starts, successfully imported images, completed batches and failed imports. Events may include Free/Pro/unknown ownership status and whether an offer was opened from the menu, size limit or a reminder. These are usage signals, not payment receipts.
- **Technical and session data:** a pseudonymous analytics identifier, session identifiers, timestamps, app/build version, device model/manufacturer, operating system, connection type and app/package information. GameAnalytics receives the network IP address when the app connects and may derive approximate location from it. Our reports include country-level statistics. This is not GPS or room location.
- **Information we do not send:** imported images or filenames, room imagery or geometry, surface measurements, spatial anchors, headset/controller positions, app-scoped Meta user IDs, email addresses or payment-card details. Room data stays on your headset. Image contents and filenames are never sent to GameAnalytics; optional browser transfer temporarily processes selected images separately as described above. The underlying Meta device services remain governed by Meta's settings and policies.

Advertising-ID tracking is disabled in our integration. We do not use these analytics for advertising or sell personal information. The identifier is pseudonymous, not a guarantee that all data is anonymous. Version 1.2.1 enabled analytics automatically without an in-app choice. In version 1.2.2 and later, usage analytics is optional and based on your consent. The app asks before starting GameAnalytics, including for users updating from 1.2.1. No usage events are collected or queued by the app before you allow analytics. Choose Allow usage statistics or No thanks; declining does not limit Free or Pro features. You can withdraw or grant consent anytime in Settings > Usage statistics. Withdrawal stops future analytics submission and local caching of new events; it does not automatically delete data already received by GameAnalytics. Contact us to request deletion or exercise applicable rights.

Developer-defined Meta In-App Analytics upload remains disabled. Toti Studio may separately view Meta's aggregate store and platform reports, such as installations, usage, performance and Pro sales.

TraceAR does not operate a user-account service or permanent developer-hosted image library and does not include advertising. Its optional transfer service uses temporary encrypted image storage as described above.

## Who receives data

Images imported locally, spatial-placement information and local preferences are processed on your device. Images you choose to send through the browser transfer service are also temporarily processed on our Hostinger-hosted server. Google processes Google sign-in and selected Drive files when you choose that import method. Toti Studio does not have remote access to that app storage. Meta processes account, entitlement and transaction information through its platform services under its own privacy policies. See [Meta's Privacy Policy](https://www.meta.com/legal/privacy-policy/).

GameAnalytics processes the analytics described above on our behalf, and Toti Studio can access the resulting reports. Its service providers may process data outside your country. See [GameAnalytics' Privacy Notice, including Information for Players](https://www.gameanalytics.com/trust/privacy-notice) for its role and data-handling information.

If you choose to contact us, we receive the contact details and information you provide so that we can respond. Please do not send payment-card details, passwords or unnecessary personal information. The optional Discord link opens an external service: information you choose to share there is subject to Discord's policies and the visibility of the channel you use.

Device-level services, including any backup you enable, are governed by the platform's settings and policies. This policy does not override Meta's handling of its own account or transaction records.

## Retention and deletion

Temporary transfer copies are deleted after headset receipt, cancellation or session-expiry cleanup as described above. Imported copies, recent-image references and preferences remain in local app storage until that data is removed. Transient tracking, spatial-placement measurements and account-check data are used during app operation rather than stored as a history by TraceAR. Saved reminder, release-note and analytics-consent preferences remain until app data is cleared. Meta controls retention of its purchase records and SDK-managed caches.

You can delete individual imported copies from My images and clear Recent history inside the app. Deleting an imported copy does not delete the original file outside TraceAR. To remove all of TraceAR's local imported copies and preferences, clear its app data using the device's app-management tools where available, or uninstall the app. Original image files outside TraceAR's app storage are not removed by uninstalling TraceAR; delete those separately through your device's file manager if desired. Check your Meta cloud-backup settings if you also want to remove or prevent restoration of a device backup.

Analytics already transmitted is stored by GameAnalytics under the service's retention and deletion arrangements; it is not confined to local headset storage. Uninstalling TraceAR stops future collection from that installation but does not itself delete analytics already sent.

### Request deletion

**All users, in every region, may request deletion free of charge by emailing [tracearcontact@gmail.com](mailto:tracearcontact@gmail.com?subject=TraceAR%20data%20deletion) with the subject “TraceAR data deletion”.** Describe the data you want deleted and provide an email address for our response. Do not send passwords, payment-card information or identity documents. We may request only the additional information reasonably necessary to identify relevant records and verify your request.

This process covers personal data under Toti Studio's control, including analytics processed on our behalf, support correspondence and any account or purchase information you supplied in that correspondence. For analytics requests, we may need the relevant pseudonymous analytics identifier to locate the records; your Meta account ID alone may not identify them. We will explain what is needed and request assistance from GameAnalytics where appropriate. Where no developer-held record exists for your app-scoped Meta user ID or IAP data, we will explain that and provide the steps for removing local app data and contacting Meta about Meta-controlled records. We will explain any legally required retention and its reason. Requests do not require a Pro purchase or payment.

 We will explain what information, if any, we hold and handle your request in accordance with applicable law. We cannot remotely erase local headset files or delete Meta's own account and purchase records. For those records, use Meta's privacy controls or contact Meta directly. Removing local app data does not cancel or refund a Meta purchase.

If you contact us, we retain correspondence only as needed to resolve your request and meet applicable legal obligations. You may request its deletion through the same contact address.

## Your choices and rights

You choose which images to import and whether to purchase Pro or open external links. Depending on applicable law, you may have rights to access, correct, delete or obtain a copy of your personal information, or restrict or object to processing. Contact us at the address above to exercise applicable rights. You may also complain to your local data-protection authority.

## Changes

We will update this page when our data practices change and revise the date above. This policy applies to TraceAR, including builds previously named TraceNest.
