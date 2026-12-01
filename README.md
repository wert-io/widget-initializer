# WertWidget initializer

`@wert-io/widget-initializer` is a helper that assists you with integrating the Wert widget into your web app.

- [WertWidget initializer](#wertwidget-initializer)
  - [Installation](#installation)
  - [Usage](#usage)
  - [Using without npm (browser `<script>` build)](#using-without-npm-browser-script-build)
  - [Options](#options)
    - [General options](#general-options)
    - [Smart contract options](#smart-contract-options)
    - [Pre-filling user data](#pre-filling-user-data)
    - [Appearance and restrictions](#appearance-and-restrictions)
    - [Extra object structure](#extra-object-structure)
      - [Adding NFT information](#adding-nft-information)
      - [Adding default wallets](#adding-default-wallets)
    - [Listeners](#listeners)
      - [Initial event listeners](#initial-event-listeners)
      - [Events](#events)
  - [Widget class methods](#widget-class-methods)
    - [Showing the module](#showing-the-module)
    - [Closing the module](#closing-the-module)
    - [Switching themes without reload](#switching-themes-without-reload)
    - [Adding event listeners](#adding-event-listeners)
    - [Removing event listeners](#removing-event-listeners)
  - [Additional notes](#additional-notes)
    - [Boolean usage](#boolean-usage)


## Installation

```
npm install @wert-io/widget-initializer
```

## Usage

```
import WertWidget from '@wert-io/widget-initializer';
```

First of all, you need to create a widget class:

```
const wertWidget = new WertWidget(options);
```

## Using without npm (browser `<script>` build)

If your app doesn't use npm/a bundler, you can load a pre-built version of this package straight from `https://javascript.wert.io/`. Two formats are published for every version, replace `VERSION` below with the package version you need (e.g. `7.0.6`):

- **IIFE** (`wert-VERSION.js`) — a classic script that exposes the widget as `window.WertWidget`:

  ```html
  <script src="https://javascript.wert.io/wert-VERSION.js"></script>
  <script>
    const wertWidget = new window.WertWidget(options);
    wertWidget.open();
  </script>
  ```

- **ES module** (`wert-VERSION.esm.js`) — can be imported directly in a `<script type="module">` or from your own JS module:

  ```html
  <script type="module">
    import WertWidget from 'https://javascript.wert.io/wert-VERSION.esm.js';

    const wertWidget = new WertWidget(options);
    wertWidget.open();
  </script>
  ```

Both files are built from this package via `npm run build-script` (see `rollup.config.js`) and published to GitHub Pages on release, so they always match the corresponding npm version.

## Options

### General options

<table>
  <tr>
    <th>Property</th>
    <th>Required</th>
    <th>Type</th>
    <th>Default value</th>
    <th>Possible value(s)</th>
    <th>Description</th>
  </tr>
  <tr>
    <td><strong>partner_id</strong></td>
    <td>required</td>
    <td><i>String</i></td>
    <td>-</td>
    <td>-</td>
    <td><strong>partner_id</strong> will be given to you upon your registration as our partner. It's required to track your commission and statistics. If you don't have one, <a href="https://wert.io/for-partners" target="_blank">contact us</a>.</td>
  </tr>
  <tr>
    <td><strong>click_id</strong></td>
    <td>optional</td>
    <td><i>String</i></td>
    <td>-</td>
    <td><code>uuid_v4()</code></td>
    <td>Unique identifier for the order that lets you track it and helps us with troubleshooting.</td>
  </tr>
  <tr>
    <td><strong>listeners</strong></td>
    <td>optional</td>
    <td><i>Object</i></td>
    <td>-</td>
    <td>See the <a href="#adding-event-listeners">listeners object structure</a></td>
    <td>Use this if you want to listen to some module events and react to them.</td>
  </tr>
  <tr>
    <td><strong>origin</strong></td>
    <td>optional</td>
    <td><i>String</i></td>
    <td><code>https://widget.wert.io</code></td>
    <td><code>https://sandbox.wert.io</code></td>
    <td>Required to initialize the module in the specific environment.</td>
  </tr>
  <tr>
    <td><strong>redirect_url</strong></td>
    <td>optional</td>
    <td><i>String</i></td>
    <td>-</td>
    <td><code>https://origin.us/item_id</code></td>
    <td>Full url string (with protocol). This link will be used for user redirection.</td>
  </tr>
  <tr>
    <td><strong>support_url</strong></td>
    <td>optional</td>
    <td><i>String</i></td>
    <td>-</td>
    <td><code>https://partner.com/support</code></td>
    <td>Full url string (with protocol). This link will be used for helping users with failed orders.</td>
  </tr>
  <tr>
    <td><strong>payment_method</strong></td>
    <td>optional</td>
    <td><i>String | String[]</i></td>
    <td><code>card</code></td>
    <td><code>card</code><br/><code>apple-pay</code><br/><code>google-pay</code><br/><code>cash-app</code><br/><code>sepa</code><br/><code>blik</code><br/><code>tr-bank-transfer</code><br/><code>upi</code><br/><code>['apple-pay', 'cash-app']</code></td>
    <td>One method (as a plain string, e.g. <code>'card'</code>) or several methods (as an array, e.g. <code>['apple-pay', 'cash-app']</code>) to pre-select and show first, in the given order. Other methods will still be available unless <code>payment_method_restriction</code> is used. Passing a single string keeps working exactly as before — passing an array is fully backward-compatible and not required. <code>tr-bank-transfer</code> is available only for TRY, and a TRY order shows only that method. <code>blik</code> is available only for PLN, and a PLN order shows only that method. <code>upi</code> is available only for INR when Wert has enabled Indian UPI for the partner, and that order shows only UPI.</td>
  </tr>
  <tr>
    <td><strong>payment_method_restriction</strong></td>
    <td>optional</td>
    <td><i>Boolean</i></td>
    <td><code>false</code></td>
    <td><code>true</code></td>
    <td>If <code>true</code>, the widget will show <b>only</b> the method(s) specified in <code>payment_method</code>, in the given order (any methods that aren’t available are ignored). If none of the specified methods are available, the widget will fall back to showing all available methods.</td>
  </tr>
</table>

### Smart contract options

<table>
  <tr>
    <th>Property</th>
    <th>Required</th>
    <th>Type</th>
    <th>Default value</th>
    <th>Possible value(s)</th>
    <th>Description</th>
  </tr>
  <tr>
    <td><strong>sc_address</strong></td>
    <td>required for smart contracts</td>
    <td><i>String</i></td>
    <td>-</td>
    <td>-</td>
    <td>Address of the smart contract where the transaction should be sent to.</td>
  </tr>
  <tr>
    <td><strong>sc_input_data</strong></td>
    <td>required for smart contracts	</td>
    <td><i>String</i></td>
    <td>-</td>
    <td>-</td>
    <td>Input data to be executed by the smart contract, in hex format. For Tezos, it must be Michelson code passed as JSON transformed into hex format.</td>
  </tr>
  <tr>
    <td><strong>signature</strong></td>
    <td>required for smart contracts	</td>
    <td><i>String</i></td>
    <td>-</td>
    <td>-</td>
    <td>Signature to sign the data for the smart contract execution. You can use our <a href ="https://www.npmjs.com/package/@wert-io/widget-sc-signer" target="_blank">signature helper</a>.</td>
  </tr>
</table>

### Pre-filling user data

<table>
  <tr>
    <th>Property</th>
    <th>Required</th>
    <th>Type</th>
    <th>Default value</th>
    <th>Possible value(s)</th>
    <th>Description</th>
  </tr>
  <tr>
    <td><strong>address</strong></td>
    <td>optional</td>
    <td><i>String</i></td>
    <td>-</td>
    <td>-</td>
    <td>User's wallet address. The address is checked for validity based on the chosen <strong>commodity</strong>. <code>BTC</code> address format is used by default. If the address is invalid, this option is ignored. Will be ignored if the session has <code>"flow_type": "simple_full_restrict"</code> or if it was passed to the session with <code>"flow_type": "simple"</code>.</td>
  </tr>
  <tr>
    <td><strong>commodity</strong></td>
    <td>optional</td>
    <td><i>String</i></td>
    <td><code>BTC</code></td>
    <td><a href="https://docs.wert.io/docs/supported-coins-and-blockchains" target="_blank">List of supported currencies</a></td>
    <td>Default commodity that will be selected in the module. Will be ignored if the session has <code>"flow_type": "simple_full_restrict"</code> or if it was passed to the session with <code>"flow_type": "simple"</code>.</td>
  </tr>
  <tr>
    <td><strong>network</strong></td>
    <td>optional</td>
    <td><i>String</i></td>
    <td><code>bitcoin</code></td>
    <td><a href="https://docs.wert.io/docs/supported-coins-and-blockchains" target="_blank">List of supported currencies</a></td>
    <td>Network that will be selected for default commodity. Will be ignored if the session has <code>"flow_type": "simple_full_restrict"</code> or if it was passed to the session with <code>"flow_type": "simple"</code>.</td>
  </tr>
  <tr>
    <td><strong>commodity_amount</strong></td>
    <td>optional</td>
    <td><i>Number</i></td>
    <td>-</td>
    <td>-</td>
    <td>Default commodity amount that will be pre-filled in the module. This option is ignored if the <strong>currency_amount</strong> has been set. Will be ignored if the session has <code>"flow_type": "simple_full_restrict"</code> or if it was passed to the session with <code>"flow_type": "simple"</code>.</td>
  </tr>
  <tr>
    <td><strong>commodities</strong></td>
    <td>optional</td>
    <td><i>String</i></td>
    <td>-</td>
    <td><a href="https://docs.wert.io/docs/supported-coins-and-blockchains" target="_blank">List of supported currencies</a></td>
    <td>Commodities that will be available in the module. By default, all commodities are present. Should contain a stringified JSON of an array of objects with commodity and network fields. Fields are filled with the same values as a default commodity and network, e.g. <code>JSON.stringify([{ commodity: 'USDC', network: 'ethereum' }])</code>. Will be ignored if the session has <code>"flow_type": "simple_full_restrict"</code>.</td>
  </tr>
  <tr>
    <td><strong>currencies</strong></td>
    <td>optional</td>
    <td><i>String</i></td>
    <td>-</td>
    <td><a href="https://docs.wert.io/docs/supported-coins-and-blockchains" target="_blank">List of supported currencies</a></td>
    <td>Set currencies to control what appears in the widget; if empty, invalid, or not passed, all supported currencies are shown, and in <code>simple_full_restrict</code> sessions a mismatched currency will result in a "Purchase can’t be made" message. Example: <code>JSON.stringify(['EUR'])</code></td>
  </tr>
  <tr>
    <td><strong>currency_amount</strong></td>
    <td>optional</td>
    <td><i>Number</i></td>
    <td>-</td>
    <td>-</td>
    <td>Default currency amount that can be pre-filled in the module. Will be ignored if the session has <code>"flow_type": "simple_full_restrict"</code> or if it was passed to the session with <code>"flow_type": "simple"</code>.</td>
  </tr>
  <tr>
    <td><strong>country_of_residence</strong></td>
    <td>optional</td>
    <td><i>String</i></td>
    <td>-</td>
    <td>code of the country</td>
    <td>User's country of residence.</td>
  </tr>
  <tr>
    <td><strong>state_of_residence</strong></td>
    <td>optional</td>
    <td><i>String</i></td>
    <td>-</td>
    <td>code of USA state</td>
    <td>User's state of residence (for the USA).</td>
  </tr>
  <tr>
    <td><strong>date_of_birth</strong></td>
    <td>optional</td>
    <td><i>String</i></td>
    <td>-</td>
    <td><code>DD/MM/YYYY</code> / <code>MM/DD/YYYY</code> (USA)	</td>
    <td>User's date of birth.</td>
  </tr>
  <tr>
    <td><strong>email</strong></td>
    <td>optional</td>
    <td><i>String</i></td>
    <td>-</td>
    <td><code>test@test.com</code></td>
    <td>User's email address.</td>
  </tr>
  <tr>
    <td><strong>full_name</strong></td>
    <td>optional</td>
    <td><i>String</i></td>
    <td>-</td>
    <td>min 3, max 69 letters; <code>RegExp(/(\w+\s)\w+/)</code></td>
    <td>User's first and last name.</td>
  </tr>
  <tr>
    <td><strong>phone</strong></td>
    <td>optional</td>
    <td><i>String</i></td>
    <td>-</td>
    <td><code>+11014321111</code> / <code>11014321111</code></td>
    <td>User's phone number in the international format (E. 164 standard). Can be with or without +. Will be ignored if <code>user_id</code> was passed to the session.</td>
  </tr>
  <tr>
    <td><strong>user_id</strong></td>
    <td>optional</td>
    <td><i>String</i></td>
    <td>-</td>
    <td><code>01K88HMYQAK47DSWB9RM3ZBNTP</code></td>
    <td>Applicable for NFT checkout only. Upon loading the Widget with user_id, sms with OTP code is automatically sent to the corresponding phone number. A user lands straight to ‘Enter OTP’ code and proceeds to log in.</td>
  </tr>
  <tr>
    <td><strong>card_country_code</strong></td>
    <td>optional</td>
    <td><i>String</i></td>
    <td>-</td>
    <td><code>US</code></td>
    <td>Card billing address alpha2 country code.</td>
  </tr>
  <tr>
    <td><strong>card_city</strong></td>
    <td>optional</td>
    <td><i>String</i></td>
    <td>-</td>
    <td><code>New York</code></td>
    <td>Card billing address city.</td>
  </tr>
  <tr>
    <td><strong>card_state_code</strong></td>
    <td>optional</td>
    <td><i>String</i></td>
    <td>-</td>
    <td><code>NY</code></td>
    <td>Card billing address alpha2 state code (For US).</td>
  </tr>
  <tr>
    <td><strong>card_post_code</strong></td>
    <td>optional</td>
    <td><i>String</i></td>
    <td>-</td>
    <td><code>12345</code></td>
    <td>Card billing address postal code.</td>
  </tr>
  <tr>
    <td><strong>card_street</strong></td>
    <td>optional</td>
    <td><i>String</i></td>
    <td>-</td>
    <td><code>### Church St</code></td>
    <td>Card billing address street.</td>
  </tr>
  <tr>
    <td><strong>display_currency</strong></td>
    <td>optional</td>
    <td><i>String</i></td>
    <td>-</td>
    <td><code>AUD</code></td>
    <td>ISO currency code to display an estimated approximate amount in that currency next to the order amount. Must differ from the currencies supported in the widget.</td>
  </tr>
</table>

### Appearance and restrictions

<table>
  <tr>
    <th>Property</th>
    <th>Required</th>
    <th>Type</th>
    <th>Default value</th>
    <th>Possible value(s)</th>
    <th>Description</th>
  </tr>
  <tr>
    <td><strong>lang</strong></td>
    <td>optional</td>
    <td><i>String</i></td>
    <td><code>en</code></td>
    <td><a href="https://docs.wert.io/docs/fiat-onramp#widget-customization" target="_blank">List of supported languages</a></td>
    <td>Defines the language in the module. Falls back to English.</td>
  </tr>
  <tr>
    <td><strong>is_crypto_hidden</strong></td>
    <td>optional</td>
    <td><i>Boolean</i></td>
    <td><code>undefined</code></td>
    <td><code>true</code></td>
    <td>
      Allows to hide crypto mentions and exchange rate for NFT purchases if it is enabled for your partner_id.
      <br/><br/>
      <i>- Please check the <a href="#boolean-usage">boolean usage note</a></i>
    </td>
  </tr>
  <tr>
    <td><strong>skip_init_navigation</strong></td>
    <td>optional</td>
    <td><i>Boolean</i></td>
    <td><code>undefined</code></td>
    <td><code>true</code></td>
    <td>
      By default, module will try to provide the closest to purchase starting route depending on provided parameters. If <code>true</code>, this navigation logic will be skipped.
      <br/><br/>
      <i>- Please check the <a href="#boolean-usage">boolean usage note</a></i>
    </td>
  </tr>
  <tr>
    <td><strong>theme</strong></td>
    <td>optional</td>
    <td><i>String</i></td>
    <td><code>undefined</code></td>
    <td><code>dark</code></td>
    <td>The theme used in the module (uses the light theme by default).</td>
  </tr>
  <tr>
    <td>
      <strong>brand_color</strong>
    </td>
    <td>optional</td>
    <td><i>String</i></td>
    <td><code>undefined</code></td>
    <td><code>#FF0000</code></td>
    <td>Custom brand color that affects the following components: primary buttons, tooltips, steppers, tabs, checkboxes, toasts, pie countdowns.</td>
  </tr>
  <tr>
    <td><strong>is_auto_logout_on_order_complete_enabled</strong></td>
    <td>optional</td>
    <td><i>Boolean</i></td>
    <td><code>undefined</code></td>
    <td><code>true</code></td>
    <td>
      When <code>true</code>, the user's auth session is silently cleared as soon as an order reaches <code>success</code> status. The success screen remains visible; no redirect occurs. Any subsequent navigation to an auth-protected route will resolve to the login page.
      <br/><br/>
      <i>- Please check the <a href="#boolean-usage">boolean usage note</a></i>
    </td>
  </tr>
  <tr>
    <td><strong>is_session_expire_on_email_mismatch</strong></td>
    <td>optional</td>
    <td><i>Boolean</i></td>
    <td><code>undefined</code></td>
    <td><code>true</code></td>
    <td>
      When <code>true</code>, the user's auth session is discarded if the <code>email</code> query parameter does not match the email of the currently logged-in user (comparison is case-insensitive). The user is redirected to the login page; no session data is preserved.
      <br/><br/>
      <i>- Please check the <a href="#boolean-usage">boolean usage note</a></i>
    </td>
  </tr>
</table>

### Extra object structure

The `extra` object is an optional object that can contain some additional data.

```
extra: {
  item_info: Object,
  wallets: Array,
}
```

#### Adding NFT information
You can add the following parameters to the **item_info** to display your NFT's name, image, the author’s avatar, the author’s name and the seller’s name in the widget.

| Property            | Type   | Description                                                                            |
|---------------------|--------|----------------------------------------------------------------------------------------|
| author_image_url    | String | The URL of the author's avatar. Example: `https://something.com/images/image.jpg`      |
| author              | String | The name of the author                                                                 |
| image_url           | String | The URL of the NFT's image                                                             |
| name                | String | The name of the NFT                                                                    |
| category            | String | The category of the NFT                                                                |
| seller              | String | The name of the NFT's seller                                                           |
| header              | String | The header to be shown instead of 'Buy token'                                          |

#### Adding default wallets
You can define the array of default **wallets** that will be prefilled when the user changes cryptocurrency. The array will be ignored if the session has `"flow_type": "simple_full_restrict"` or if `address` was passed to the session with `"flow_type": "simple"`. Non-valid addresses will be ignored. 

The wallet object structure:

| Property | Type   | Description                                                                                                             |
|----------|--------|-------------------------------------------------------------------------------------------------------------------------|
| name     | String | Example: `ETH`. See the [list of supported currencies](https://docs.wert.io/docs/supported-coins-and-blockchains).      |
| network  | String | Example: `ethereum`. See the [list of supported currencies](https://docs.wert.io/docs/supported-coins-and-blockchains). |
| address  | String | The wallet address. Non-valid addresses will be ignored.                                                                |

### Listeners

#### Initial event listeners

Simply include the `listeners` object in the following format, where the key is the event type and the value is your callback.

```
const widget = new WertWidget({
  ...options,
  listeners: {
    position: data => console.log('step:', data.step),
  },
});
```

#### Events

<table>
  <tr>
    <th>Event type</th>
    <th>Data</th>
    <th>Description</th>
  </tr>
  <tr>
    <td>
      <strong>close</strong>
    </td>
    <td>
      <code> undefined </code>
    </td>
    <td>
      An event raised by module when the user closes a widget.
    </td>
  </tr>
  <tr>
    <td>
      <strong>error</strong>
    </td>
  <td>

  ```
  {
    name: String
    message: String
  }
  ```

  </td>
    <td>
    Information about an error that occurred in the module.
    </td>
  </tr>
  <tr>
    <td>
      <strong>loaded</strong>
    </td>
    <td>
      <code> undefined </code>
    </td>
    <td>
     The module has the necessary data and is ready to work. In case extra data was used, it's ready to receive it. This event can be duplicated if there was a 3D Secure redirection.
    </td>
  </tr>
  <tr>
    <td>
      <strong>payment-status</strong>
    </td>
  <td>

  ```
  { 
    status: String
    payment_id: String 
    order_id: String
    tx_id: String // if available
    external_order_id: string;
  }
  ```

  </td>
    <td>
      Possible statuses: <code>pending</code>, <code>canceled</code>, <code>failed</code>, <code>success</code>, <code>failover</code>. Event for each status can be not unique.
    </td>
  </tr>
  <tr>
    <td>
      <strong>position</strong>
    </td>
  <td>

  ```
  {
    step: String
  }
  ```

  </td>
    <td>
      Informs about the changes in user's position in the flow.
    </td>
  </tr>
  <tr>
    <td>
      <strong>rate-update</strong>
    </td>
  <td>

  ```
  { 
    ticker: String, 
    fee_percent: String,
    currency_amount: String,
    fee_amount: String,
    commodity_amount: String,
    purchase_amount: String,
    miner_fee: String,
    currency_miner_fee: String
  }
  ```

  </td>
    <td>
      Information on when does the widget updates the rate.
    </td>
  </tr>
</table>

## Widget class methods

| Method                   | Description                               |
|--------------------------|-------------------------------------------|
| **open**                 | Mounts module in DOM and makes it visible |
| **updateTheme**          | Switches the theme without reload         |
| **addEventListeners**    | Adds event listeners                      |
| **removeEventListeners** | Removes event listeners                   |
| **close**                | Closes the widget                         |

### Showing the module

After creating an instance of the widget class, you can call the `open` method to show the module to the user:

```
wertWidget.open();
```

### Closing the module

You can call the `close` method to close and remove the widget modal at any time:

```
wertWidget.close();
```

### Switching themes without reload

To switch to another theme without reloading the whole widget you can use the `updateTheme` method:

```
wertWidget.updateTheme({
  theme: 'dark', // undefined — for the default light theme 
  brand_color: '#FF0000',
});
```

Please note that this **method should be called only after the widget is fully loaded**.

### Adding event listeners

If you want to listen to the [widget events](#events), you can use the `addEventListeners` method. Pass an object of 
listeners to add listeners, potentially rewriting the existing listeners of the same type:

```
wertWidget.addEventListeners({
  position: data => console.log('step:', data.step),
});
```

### Removing event listeners

If you want to stop listening to the [widget events](#events), you can use the `removeEventListeners` method. Pass an event 
type, array of 
the event types or nothing to remove a listener, multiple listeners or all listeners:

```
wertWidget.removeEventListeners('rate-update');
```
or
```
wertWidget.removeEventListeners([ 'rate-update', 'payment-status' ]);
```
or
```
wertWidget.removeEventListeners();
```

## Additional notes

*Additional information about the library usage*

### Boolean usage

Please note that any value passed to the property with the boolean type will be considered <code>true</code>.<br/>
Example: <code>is_crypto_hidden: "test"</code> will be equal to <code>is_crypto_hidden: true</code>.
