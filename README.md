# RIM CHAIN Explorer

A modern, responsive blockchain explorer for RIM CHAIN. Built with Next.js 14, React 18, and Tailwind CSS.

## Features

- 🔍 **Real-time Block Explorer** - View blocks, transactions, and addresses
- 📊 **Network Statistics** - Live network metrics and analytics
- 🔎 **Advanced Search** - Search by block height, transaction hash, or address
- 📱 **Responsive Design** - Works perfectly on desktop and mobile
- ⚡ **Fast Performance** - Optimized for speed and user experience
- 🎨 **Modern UI/UX** - Beautiful interface with RIM CHAIN branding

## Tech Stack

- **Frontend**: Next.js 14, React 18, TypeScript
- **Styling**: Tailwind CSS
- **Icons**: Lucide React
- **API**: Next.js API Routes
- **Data**: Mock blockchain data (easily replaceable with real API)

## Getting Started

### Prerequisites

- Node.js 18+ 
- npm or yarn

### Installation

1. Clone the repository:
```bash
git clone <repository-url>
cd mars-chain-explorer
```

2. Install dependencies:
```bash
npm install
```

3. Run the development server:
```bash
npm run dev
```

4. Open [http://localhost:3000](http://localhost:3000) in your browser.

## Project Structure

```
rim-chain-explorer/
├── app/                    # Next.js 14 app directory
│   ├── api/               # API routes
│   │   ├── blocks/        # Block-related endpoints
│   │   ├── transactions/  # Transaction endpoints
│   │   ├── stats/         # Network statistics
│   │   └── ...
│   ├── blocks/            # Blocks page
│   ├── transactions/      # Transactions page
│   ├── block/[height]/    # Individual block page
│   ├── transaction/[hash]/ # Individual transaction page
│   ├── globals.css        # Global styles
│   ├── layout.tsx         # Root layout
│   └── page.tsx           # Home page
├── components/            # Reusable React components
│   ├── Header.tsx         # Navigation header
│   ├── Footer.tsx         # Footer component
│   ├── SearchBar.tsx      # Search functionality
│   ├── BlockCard.tsx      # Block display card
│   ├── TransactionCard.tsx # Transaction display card
│   └── StatsCard.tsx      # Statistics display card
├── public/                # Static assets
├── package.json           # Dependencies and scripts
├── tailwind.config.js     # Tailwind CSS configuration
├── tsconfig.json          # TypeScript configuration
└── README.md              # This file
```

## API Endpoints

### Blocks
- `GET /api/blocks` - Get list of blocks with pagination
- `GET /api/block/[height]` - Get specific block details

### Transactions
- `GET /api/transactions` - Get list of transactions with pagination
- `GET /api/transaction/[hash]` - Get specific transaction details

### Statistics
- `GET /api/stats` - Get network statistics

## Features Overview

### Home Page
- Network statistics dashboard
- Recent blocks and transactions
- Global search functionality
- Real-time updates

### Block Explorer
- Detailed block information
- Transaction lists within blocks
- Navigation between blocks
- Copy-to-clipboard functionality

### Transaction Explorer
- Complete transaction details
- Address linking
- Status indicators
- Gas and fee information

### Search Functionality
- Smart search that detects:
  - Block numbers (e.g., "12345")
  - Transaction hashes (0x...)
  - Address hashes (0x...)
- Real-time suggestions
- Quick navigation

## Customization

### Styling
The explorer uses Tailwind CSS with a custom RIM CHAIN color scheme:
- Primary: `#ff6b35` (RIM Orange)
- Secondary: `#f7931e` (RIM Gold)
- Dark: `#1a1a1a`
- Gray: `#2d2d2d`

### Data Integration
To connect to a real blockchain:

1. Replace mock data generators in `/app/api/` with real API calls
2. Update data models to match your blockchain's structure
3. Configure WebSocket connections for real-time updates
4. Add authentication if needed

### Adding New Features
- Create new API routes in `/app/api/`
- Add new pages in `/app/`
- Create reusable components in `/components/`
- Update navigation in `Header.tsx`

## Deployment

### Vercel (Recommended)
1. Push your code to GitHub
2. Connect your repository to Vercel
3. Deploy automatically

### Other Platforms
```bash
npm run build
npm start
```

## Contributing

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Test thoroughly
5. Submit a pull request

## License

MIT License - see LICENSE file for details

## Support

For support and questions:
- Create an issue on GitHub
- Contact: info@rim-chain.io

---

Built with ❤️ for the RIM CHAIN community
