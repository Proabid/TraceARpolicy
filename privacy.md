# TraceAR Privacy Policy

Last updated: 29 October 2026

## Who is responsible

TraceAR is a mixed-reality image tracing application for Meta Quest, published under the developer name Toti Studio. The person or legal entity responsible for its data processing is **Abdulbari Abdlbari, Sweden**. For privacy questions or deletion requests, contact **tracearcontact@gmail.com**.

## Data the app processes

- **Images you choose:** TraceAR reads images you explicitly select through the device's file picker and stores imported copies in its local app storage. It uses these images to display tracing references. TraceAR does not upload your images to a developer-operated server.
- **Local preferences and recent images:** The app stores your measurement-unit preference and references to recently selected images on your device. It also stores which release notes you have seen, when a Pro offer was last displayed, active-use time since that offer, and whether you chose not to receive further automatic Pro reminders. These settings support the interface and limit repeated prompts; they are not uploaded to Toti Studio.
- **Headset and controller tracking:** The app uses device-provided positions, orientations and controller inputs during use to place and manipulate images and menus. TraceAR does not maintain a tracking-history database or transmit tracking data to Toti Studio.
- **Passthrough:** Meta Quest provides the view of your surroundings used for mixed reality. TraceAR does not record or upload passthrough video to Toti Studio.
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

TraceAR does not collect or transmit developer-defined usage events through Meta In-App Analytics. It does not start a custom analytics collector, maintain a custom usage-event history, or send custom session, feature-use or purchase-funnel events.

Toti Studio may view aggregate store and platform reports provided by Meta, such as installations, usage, performance and Pro sales. Meta produces these reports through its own platform services; this is separate from developer-defined analytics events sent by TraceAR. Meta's processing is governed by its policies.

TraceAR does not operate a user-account service or developer-hosted image storage, include advertising, or sell personal information. Local Pro-reminder timing and active-use time are used only to limit repeated offers and are not uploaded to Toti Studio.

## Who receives data

Images, spatial-placement information and local preferences are processed on your device. Toti Studio does not have remote access to that app storage. Meta processes account, entitlement and transaction information through its platform services under its own privacy policies. See [Meta's Privacy Policy](https://www.meta.com/legal/privacy-policy/).

If you choose to contact us, we receive the contact details and information you provide so that we can respond. Please do not send payment-card details, passwords or unnecessary personal information. The optional Discord link opens an external service: information you choose to share there is subject to Discord's policies and the visibility of the channel you use.

Device-level services, including any backup you enable, are governed by the platform's settings and policies. This policy does not override Meta's handling of its own account or transaction records.

## Retention and deletion

Imported copies, recent-image references and preferences remain in local app storage until that data is removed. Transient tracking, spatial-placement measurements and account-check data are used during app operation rather than stored as a history by TraceAR. Saved reminder and release-note preferences remain until app data is cleared. Meta controls retention of its purchase records and SDK-managed caches.

You can delete individual imported copies from My images and clear Recent history inside the app. Deleting an imported copy does not delete the original file outside TraceAR. To remove all of TraceAR's local imported copies and preferences, clear its app data using the device's app-management tools where available, or uninstall the app. Original image files outside TraceAR's app storage are not removed by uninstalling TraceAR; delete those separately through your device's file manager if desired. Check your Meta cloud-backup settings if you also want to remove or prevent restoration of a device backup.

### Request deletion

**All users, in every region, may request deletion free of charge by emailing [tracearcontact@gmail.com](mailto:tracearcontact@gmail.com?subject=TraceAR%20data%20deletion) with the subject “TraceAR data deletion”.** Describe the data you want deleted and provide an email address for our response. Do not send passwords, payment-card information or identity documents. We may request only the additional information reasonably necessary to identify relevant records and verify your request.

This process covers personal data under Toti Studio's control, including support correspondence and any account or purchase information you supplied in that correspondence. Where no developer-held record exists for your app-scoped Meta user ID or IAP data, we will explain that and provide the steps for removing local app data and contacting Meta about Meta-controlled records. We will explain any legally required retention and its reason. Requests do not require a Pro purchase or payment.

 We will explain what information, if any, we hold and handle your request in accordance with applicable law. We cannot remotely erase local headset files or delete Meta's own account and purchase records. For those records, use Meta's privacy controls or contact Meta directly. Removing local app data does not cancel or refund a Meta purchase.

If you contact us, we retain correspondence only as needed to resolve your request and meet applicable legal obligations. You may request its deletion through the same contact address.

## Your choices and rights

You choose which images to import and whether to purchase Pro or open external links. Depending on applicable law, you may have rights to access, correct, delete or obtain a copy of your personal information, or restrict or object to processing. Contact us at the address above to exercise applicable rights. You may also complain to your local data-protection authority.

## Changes

We will update this page when our data practices change and revise the date above. This policy applies to TraceAR, including builds previously named TraceNest.
