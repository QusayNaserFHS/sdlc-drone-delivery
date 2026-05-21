# 16. UI/UX — Customer App — 0b51da59

**Surface:** Customer mobile app (React Native, iOS + Android)

## Screens
- **OnboardingScreen** — Welcome + phone verification + delivery address picker
- **HomeScreen** — Quick-order + reorder + status of in-flight orders
- **CatalogScreen** — Browse products, filter, search
- **ProductScreen** — Product detail + add to cart
- **CartScreen** — Review items + delivery address + ETA
- **CheckoutScreen** — Payment + delivery instructions + landing pad designation
- **TrackingScreen** — Live map: drone position + ETA + voice 'where is my order'
- **DeliveryConfirmScreen** — Confirm receipt via AprilTag scan or tap-to-confirm
- **OrderHistoryScreen** — Past orders + receipts + report-an-issue
- **ProfileScreen** — Account, payment methods, addresses, notifications

## Permissions
- location (precise, while-using)
- camera (delivery confirm)
- notifications (push)

## Offline
- Cart + addresses cached; sync on reconnect; tracking only when online

## i18n
- en-US (v1), es-US (v2), ar (v3 if MENA expansion)

## A11y
- VoiceOver + TalkBack; dynamic-type respected; high-contrast mode

## Anti-features (privacy commitments)
- No background tracking
- No selling data to third parties
- Camera off after confirm