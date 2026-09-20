# WhatsTee

WhatsTee is a browser extension that adds WhatsApp links to candidate profiles in [Recruitee](https://recruitee.com/). Clicking a link opens a WhatsApp conversation using the candidate's phone number.

## Installation

1. Clone this repository.
2. Open your browser's extensions page:
   - Chrome/Edge: `chrome://extensions`
   - Firefox: `about:debugging#/runtime/this-firefox`
3. Enable **Developer mode**.
4. Click **Load unpacked** (Chrome/Edge) or **Load Temporary Add-on** (Firefox) and select the repository folder.

## Usage

Open a candidate's profile on Recruitee (`app.recruitee.com`). WhatsTee adds WhatsApp links to the candidate's contact information. Clicking a link opens WhatsApp in a new tab with that number.

Phone numbers are normalized for Brazil. Numbers without a DDD are assumed to use Brazil's DDD 47, and the country code 55 is added when needed.

## Development

```bash
npm install
npm run lint
```

## Limitations

WhatsTee relies on Recruitee's current page structure to locate candidate phone numbers and contact information. Changes to Recruitee's interface may require updates to the extension.
