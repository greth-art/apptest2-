# Account Ledger App

A simple React-based application for managing an account ledger. Users can add charges, mark them as processed, and track them all in one place.

## Features

- ✅ Add new charges with description, amount, and date
- ✅ Mark charges as processed/checked off
- ✅ Delete charges
- ✅ Persistent storage using browser localStorage
- ✅ Responsive UI

## Getting Started

### Prerequisites
- Node.js (v14 or higher)
- npm or yarn

### Installation

1. Clone the repository
```bash
git clone https://github.com/greth-art/apptest2-.git
cd apptest2-
```

2. Install dependencies
```bash
npm install
```

3. Start the development server
```bash
npm start
```

4. Open [http://localhost:3000](http://localhost:3000) to view it in your browser.

## Usage

1. **Add a Charge**: Fill in the description, amount, and date, then click "Add Charge"
2. **Mark as Processed**: Check the checkbox next to any charge to mark it as processed
3. **Delete a Charge**: Click the "Delete" button to remove a charge from the ledger

All data is automatically saved to your browser's local storage.
