# 🚀 Blockchain Crowd Funding Platform

A decentralized crowdfunding platform built on Ethereum blockchain using Web3 technologies. This project allows users to create campaigns, donate to causes, and track funding progress in a transparent, secure manner.

## ✨ Features

- **Campaign Creation**: Create crowdfunding campaigns with custom goals, deadlines, and descriptions
- **Secure Donations**: Donate ETH to campaigns with blockchain transparency
- **Real-time Tracking**: Monitor campaign progress and donation history
- **User Profiles**: View and manage your created campaigns
- **Responsive Design**: Modern UI built with React and Tailwind CSS

## 🏗️ Tech Stack

### Frontend
- **React 18** - Modern React with hooks
- **Vite** - Fast build tool and dev server
- **Tailwind CSS** - Utility-first CSS framework
- **Thirdweb SDK** - Web3 integration and wallet connection
- **Ethers.js** - Ethereum blockchain interaction

### Backend
- **Solidity 0.8.9** - Smart contract development
- **Hardhat** - Ethereum development environment
- **Thirdweb** - Contract deployment and management

## 🚀 Quick Start

### Prerequisites
- Node.js (v16 or higher)
- npm or yarn
- MetaMask wallet
- Git

### Installation

1. **Clone the repository**
   ```bash
   git clone https://github.com/Anurag03singh/Blockhain-Crowd-Funding-Platforms.git
   cd Blockhain-Crowd-Funding-Platforms
   ```

2. **Install dependencies**
   ```bash
   # Install smart contract dependencies
   cd web3
   npm install
   
   # Install frontend dependencies
   cd ../client
   npm install
   ```

3. **Environment Setup**
   ```bash
   # Create .env file in web3 directory
   cd ../web3
   echo "PRIVATE_KEY=your_private_key_here" > .env
   ```

4. **Deploy Smart Contract**
   ```bash
   cd web3
   npm run deploy
   ```

5. **Update Contract Address**
   - Copy the deployed contract address
   - Update `client/src/index.jsx` with the new contract address

6. **Start the Application**
   ```bash
   cd client
   npm run dev
   ```

## 📁 Project Structure

```
Blockchain-Crowd-Funding-master/
├── client/                 # React frontend application
│   ├── src/
│   │   ├── components/     # Reusable UI components
│   │   ├── pages/         # Main application pages
│   │   ├── assets/        # Images and icons
│   │   ├── utils/         # Helper functions
│   │   └── index.jsx      # Context and state management
│   ├── package.json
│   └── vite.config.js
├── web3/                  # Smart contract backend
│   ├── contracts/         # Solidity smart contracts
│   │   └── CrowdFunding.sol
│   ├── hardhat.config.js  # Blockchain configuration
│   └── package.json
└── README.md
```

## 🔧 Smart Contract Functions

- `createCampaign()` - Creates new crowdfunding campaigns
- `donateToCampaign()` - Handles ETH donations
- `getCampaigns()` - Retrieves all campaigns
- `getDonators()` - Gets donation history for campaigns

## 🌐 Network Configuration

- **Network**: Goerli Testnet (Chain ID: 5)
- **Currency**: ETH
- **Wallet**: MetaMask integration

## 🐛 Recent Bug Fixes

This version includes several critical bug fixes:

1. **Fixed Context Import Issues** - Corrected all import paths for React context
2. **Smart Contract Validation** - Fixed deadline validation logic
3. **Missing Dependencies** - Added required packages (uuid)
4. **Configuration Errors** - Fixed Hardhat private key configuration
5. **Export Issues** - Added missing useStateContext hook export

## 🤝 Contributing

1. Fork the repository
2. Create your feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

## 📝 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## 🔗 Links

- [Live Demo](https://your-demo-link.com) (Coming Soon)
- [Smart Contract](https://goerli.etherscan.io/address/0x978953AEFF4C60477FE4159B2ADCe7415938C923)
- [Thirdweb Documentation](https://portal.thirdweb.com/)

## ⚠️ Important Notes

- This project uses Goerli testnet - make sure you have test ETH
- Always verify contract addresses before making transactions
- Keep your private keys secure and never commit them to version control

## 🆘 Support

If you encounter any issues or have questions:

1. Check the [Issues](https://github.com/Anurag03singh/Blockhain-Crowd-Funding-Platforms/issues) page
2. Create a new issue with detailed description
3. Join our community discussions

---

**Built with ❤️ using Web3 technologies**
