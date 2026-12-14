<h2><img src="https://raw.githubusercontent.com/OmarWaked/Lynx/main/src/lynx.png" width="36" height="36" align="absmiddle" alt=""> Lynx checkout guide</h2>

A shopper shows a one-time QR code. The cashier scans it and sends the itemized receipt. The register waits for the shopper’s app to confirm that it saved the receipt.

[Watch a checkout](https://github.com/OmarWaked/Lynx/blob/main/docs/checkout.gif) · [Connect two devices](https://github.com/OmarWaked/Lynx/blob/main/docs/devices.md) · [Build the Arduino register](https://github.com/OmarWaked/Lynx/blob/main/firmware/README.md)

### Try a checkout on one computer

With Node.js 26 and Git installed, run the following commands.

```sh
git clone https://github.com/OmarWaked/Lynx.git
cd Lynx
npm ci
npm run dev
```

Open [Lynx](http://127.0.0.1:5173) on the same computer. On a narrow screen, choose **Try register** to see the cashier’s side.

1. Increase **Oat milk** to two cartons. The basket should show six items totaling **$37.54**.
2. Choose **Scan shopper code**. The demo reads the QR code from the shopper’s screen. Each code expires after five minutes.
3. Select **Send receipt**. Look for **Receipt saved** on the shopper’s side and **Receipt delivered** at the register.
4. Check the quantities and total on the saved receipt. Choose **3 matching deals** and save the Oatly offer. You can reopen the purchase later under **Receipts**.

To give someone a standalone copy, run `npm run demo` and share `dist/demo/Lynx.html`. It runs both sides of the checkout in one desktop browser.

The products and offers are examples. The demo takes no payment and redeems no coupons.

### What does a purchase tell you?

Open **Pantry** and select **Oat milk**. The sample history shows a preference for two 64 fl oz cartons and a typical seven-day gap between purchases. Lynx uses those gaps to estimate the next shopping date. To track when you actually run out, choose **I ran out today** on two separate dates. Lynx reports that interval separately.

[How Lynx calculates preferences and restock dates](https://github.com/OmarWaked/Lynx/blob/main/docs/insights.md)

### Test a real scan

Follow the [device guide](https://github.com/OmarWaked/Lynx/blob/main/docs/devices.md) to connect a phone and a register to the same HTTPS relay. Show the phone’s code to the register camera or a USB 2D scanner. The optional [Arduino Uno button](https://github.com/OmarWaked/Lynx/blob/main/firmware/README.md) can trigger delivery and light its LED when the shopper’s app confirms the save.

| If you see this | Check this first |
| --- | --- |
| Code expired | Show a fresh code and scan again. |
| Camera unavailable | Allow camera access over HTTPS or use a USB 2D scanner. |
| No delivery confirmation | Keep the shopper app open, check that both devices use the same relay and look in **Receipts** before retrying. |

See the [receipt protocol](https://github.com/OmarWaked/Lynx/blob/main/docs/protocol.md) for message formats and delivery behavior.
