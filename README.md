# UWB Navigator Web Dashboard

Real-time web dashboard for monitoring and visualizing Ultra-Wideband (UWB) tracking data from iOS devices with automatic Bonjour/mDNS device discovery.

## Recent Updates (December 2025)

### Smart Contract Integration & Navigation Completion
- **Navigation Completion Flow**: Added support for "Reached Destination" button in iOS app
- **Smart Contract Creation**: Automatic contract generation when navigator reaches destination
- **WebSocket Real-time Updates**: Live smart contract updates via WebSocket connection
- **Fixed WebSocket Message Handling**: Corrected message structure for navigator completion events
- **Contract Dashboard**: Display smart contracts with navigator, destination, price, and status

### Light Mode UI Overhaul
- **Clean Light Theme**: Converted from dark mode to professional light mode with white backgrounds
- **Enhanced Typography**: Increased font sizes for better readability (Agent ID: text-lg font-semibold, QoD labels: text-sm)
- **Improved Visual Design**: Reduced card heights from 100px to 80px for better aesthetics
- **Better Badge Styling**: Enhanced status and QoD badges with improved padding and typography
- **Optimized Layout**: Perfect symmetry between anchors and navigators sections
- **Corporate Branding**: Added Nisshinbo Holdings Inc. copyright notice
- **iPhone-style Battery Indicators**: Visual battery bars with color-coded status
- **San Francisco Font**: Uses SF Pro Display/Text for Apple ecosystem consistency
- **Multi-port Scanning**: Support for device discovery across multiple ports
- **Anchor-to-Anchor Connections**: Display ground truth data between anchor devices

## Overview

This web application provides a real-time dashboard interface for the UWB Navigator iOS app, displaying:
- Active anchor devices and their status
- Navigator devices and their tracked distances
- Battery levels and connection states with iPhone-style indicators
- Distance measurements with centimeter precision
- Error tracking and analysis with color-coded badges
- Anchor-to-anchor ground truth data visualization

## Features

- **Automatic Device Discovery**: iOS devices automatically discovered via FastAPI/Bonjour - no manual IP configuration
- **Real-time Data Updates**: Polls aggregated data from FastAPI server every second
- **Role-based Display**: Automatically separates anchors and navigators in appropriate columns
- **Multi-device Tracking**: Monitor unlimited anchors and navigators simultaneously
- **Distance Visualization**: Display precise UWB distance measurements
- **iPhone-style Battery Monitoring**: Visual battery bars with gradient colors
- **Connection Status**: Visual indicators for device states
- **Responsive Design**: Works on desktop and tablet displays
- **Light Mode Optimized**: Clean, professional light theme with enhanced readability

## Tech Stack

- **Framework**: Next.js 14.2
- **UI Components**: shadcn/ui with Radix UI primitives
- **Styling**: Tailwind CSS
- **Charts**: Recharts for data visualization
- **Icons**: Lucide React
- **TypeScript**: Full type safety

## Prerequisites

- Node.js 18+ and npm/yarn
- Python 3.8+ (for FastAPI server)
- iOS device(s) running UWB Navigator app
- Same WiFi network for all devices and computer
- FastAPI server running with Bonjour discovery

## Installation

1. Clone the repository:
```bash
git clone https://github.com/subha-v/UWBNavigator-Web.git
cd UWBNavigator-Web/uwb-navigator-web
```

2. Install dependencies:
```bash
npm install
```

3. Configure environment:
```bash
cp .env.local.example .env.local
# Default configuration points to http://localhost:8000 (FastAPI server)
```

4. Start the FastAPI server (in UWBNavigator directory):
```bash
cd path/to/UWBNavigator
./start_server.sh
```

5. Start the development server:
```bash
npm run dev
```

6. Open http://localhost:3002 in your browser

## Configuration

### Automatic Device Discovery (NEW!)

Devices are now automatically discovered via Bonjour/mDNS - no manual IP configuration needed!

### Environment Variables

```env
# FastAPI Server URL (default works for local development)
NEXT_PUBLIC_FASTAPI_URL=http://localhost:8000

# Optional: WebSocket URL for real-time updates
NEXT_PUBLIC_WS_URL=ws://localhost:8000/ws
```

### Manual Device Registration (Fallback)

If Bonjour discovery isn't working, you can manually register devices:

```bash
curl -X POST "http://localhost:8000/api/register?ip=[DEVICE_IP]&port=8080"
```

## Usage

### Dashboard Panels

#### Anchors Panel
Displays anchor devices that navigators can track:
- Device ID and name
- Destination location
- Battery percentage
- Connection status (connected/disconnected)
- Number of connected navigators
- Measured distance and error metrics

#### Navigators Panel
Shows navigator devices actively tracking anchors:
- Device ID and name
- Target anchor being tracked
- Battery percentage
- Status (idle/active)
- Number of connected anchors
- Distance measurements to each anchor

### Connection States

- **🟢 Connected**: Successfully receiving data from iOS app
- **🔴 Disconnected**: Cannot reach iOS device API
- **⚠️ Error**: Connection issue or network problem

### Data Updates

- Dashboard polls iOS API every 1000ms
- All data is real-time from actual UWB measurements
- No mock or simulated data when disconnected
- Empty tables shown when no devices connected

## API Integration

The webapp connects to the iOS app's HTTP server:

### Endpoints Used

- `GET /api/status` - Device status and info
- `GET /api/anchors` - Anchor devices data
- `GET /api/navigators` - Navigator devices data
- `GET /api/distances` - Distance measurements

### Data Format

#### Anchor Data
```typescript
{
  id: string
  name: string
  destination: string
  battery: number
  status: "connected" | "disconnected"
  connectedNavigators: number
  measuredDistance?: number
  groundTruthDistance?: number
  distanceError?: number
}
```

#### Navigator Data
```typescript
{
  id: string
  name: string
  targetAnchor: string
  battery: number
  status: "idle" | "active"
  connectedAnchors: number
  distances: Record<string, number>
}
```

## Development

### Detailed Project Structure

```
UWBNavigator-Web/
├── 🌐 Next.js Web Application (uwb-navigator-web/)
│   ├── app/                                # Next.js 14 app directory
│   │   ├── layout.tsx                      # Root layout with metadata and analytics
│   │   ├── page.tsx                        # Main Guardian Console dashboard
│   │   ├── globals.css                     # Global CSS styles and variables
│   │   └── api/                            # API routes
│   │       └── navigator-update/           # Navigator completion endpoint
│   │           └── route.ts                # POST/GET handlers for navigator updates
│   │
│   ├── components/                         # React components
│   │   ├── theme-provider.tsx              # Theme context provider
│   │   └── ui/                             # shadcn/ui component library
│   │       ├── alert-dialog.tsx            # Modal dialog components
│   │       ├── aspect-ratio.tsx            # Aspect ratio utilities
│   │       ├── button.tsx                  # Button component with variants
│   │       ├── card.tsx                    # Card layout components
│   │       ├── chart.tsx                   # Data visualization components
│   │       ├── hover-card.tsx              # Hover overlay components
│   │       ├── input-otp.tsx               # OTP input components
│   │       ├── input.tsx                   # Form input components
│   │       ├── pagination.tsx              # Pagination controls
│   │       ├── popover.tsx                 # Popover components
│   │       ├── progress.tsx                # Progress bar components
│   │       ├── slider.tsx                  # Range slider components
│   │       ├── tabs.tsx                    # Tab navigation components
│   │       ├── toast.tsx                   # Toast notification components
│   │       ├── toaster.tsx                 # Toast container
│   │       └── use-mobile.tsx              # Mobile detection hook
│   │
│   ├── hooks/                              # Custom React hooks
│   │   ├── use-mobile.ts                   # Mobile breakpoint detection
│   │   └── use-toast.ts                    # Toast notification management
│   │
│   ├── lib/                                # Utility libraries
│   │   └── utils.ts                        # Class name utilities (cn function)
│   │
│   ├── public/                             # Static assets
│   │   ├── favicon.ico                     # Site favicon
│   │   └── images/                         # Static images
│   │
│   ├── styles/                             # Additional styling
│   │   └── globals.css                     # Global styles (legacy)
│   │
│   └── Configuration Files
│       ├── package.json                    # Dependencies and scripts
│       ├── tailwind.config.ts              # Tailwind CSS configuration
│       ├── tsconfig.json                   # TypeScript configuration
│       ├── next.config.js                  # Next.js configuration
│       ├── postcss.config.js               # PostCSS configuration
│       ├── .env.local.example              # Environment variables template
│       └── components.json                 # shadcn/ui component configuration
│
├── 🐍 Image Similarity Service (similarity/)
│   └── image_similarity.py                 # SigLIP + SSIM similarity analysis
│
├── 📊 Legacy Files (Root Level)
│   ├── app/                                # Legacy app directory
│   │   ├── layout.tsx                      # Legacy root layout
│   │   ├── page.tsx                        # Legacy main page
│   │   └── api/navigator-update/           # Legacy navigator update API
│   │       └── route.ts                    # Legacy API handlers
│   │
│   ├── components/                         # Legacy components
│   │   ├── theme-provider.tsx              # Legacy theme provider
│   │   └── ui/                             # Legacy UI components
│   │
│   ├── hooks/                              # Legacy hooks
│   ├── lib/                                # Legacy utilities
│   ├── public/                             # Legacy static assets
│   ├── styles/                             # Legacy styles
│   │
│   └── Configuration Files
│       ├── tailwind.config.ts              # Legacy Tailwind config
│       ├── tsconfig.json                   # Legacy TypeScript config
│       ├── next.config.mjs                 # Legacy Next.js config
│       ├── postcss.config.mjs              # Legacy PostCSS config
│       └── components.json                 # Legacy component config
│
└── 📋 Project Files
    ├── README.md                           # This documentation
    ├── LICENSE                             # MIT license
    └── .gitignore                          # Git ignore rules
```

### Function-Level Interface Documentation

#### 🔑 Main Dashboard Component

**Guardian Console** (`/uwb-navigator-web/app/page.tsx`)
```typescript
// Primary React Component
export default function GuardianConsole(): JSX.Element

// Core Data Interfaces
interface Anchor {
    id: string;                    // UserSession.userId from iOS app
    name: string;                  // UserSession.displayName or device name
    destination: string;           // AnchorDestination (Window/Kitchen/Meeting Room)
    battery: number;              // UIDevice.current.batteryLevel * 100
    status: "idle" | "active";
    connectedNavigators: number;   // Count of connected navigators
    qod?: number | null;          // Quality of Distance score (0-100)
    navigatorDistances?: Array<{
        id: string;               // Navigator user ID
        name: string;             // Navigator display name
        distance?: number;        // UWB measured distance in meters
    }>;
    anchorConnections?: Array<{
        connectedTo: string;        // Other anchor's destination name
        connectedToId: string;      // Other anchor's user ID
        peerId?: string;           // MultipeerConnectivity peer ID
        measuredDistance?: number;  // UWB measured distance
        expectedDistance?: number;  // Ground truth distance
        distanceError?: number;     // Absolute error in meters
        percentError?: number;      // Percentage error
    }>;
}

interface Navigator {
    id: string;                    // UserSession.userId from iOS app
    name: string;                  // UserSession.displayName or device name
    targetAnchor: string;          // selectedAnchorName from iOS app
    battery: number;              // UIDevice.current.batteryLevel * 100
    status: "active" | "idle";
    connectedAnchors: number;     // connectedAnchors.count from iOS app
    distances: {[anchorId: string]: number}; // anchorDistances from iOS app
    qod?: number | null;          // Quality of Distance score (0-100)
}

interface SmartContract {
    txId: string;                 // Unique transaction identifier
    robotId: string;              // Navigator device identifier
    anchors: string[];            // List of anchor destinations
    anchorPhone?: string;         // Anchor phone/destination name
    asset: string;                // Asset being transacted
    price: number;                // Transaction price
    currency: "credits" | "USDC"; // Currency type
    status: "Pending" | "Executing" | "Settled" | "Failed";
    qodQuorum: "Pass" | "Fail";   // Quality of Data quorum result
    timestamp: Date;              // Contract creation timestamp
    dop: number;                  // Dilution of Precision
    minAnchors: number;           // Minimum required anchors
    actualAnchors: number;        // Actual anchors used
    navigatorId: string;          // Navigator user ID
}

// State Management Hooks
const [anchors, setAnchors] = useState<Anchor[]>([])
const [navigators, setNavigators] = useState<Navigator[]>([])
const [contracts, setContracts] = useState<SmartContract[]>([])
const [searchTerm, setSearchTerm] = useState("")
const [selectedTab, setSelectedTab] = useState("anchors")

// Data Fetching Functions
const fetchData = useCallback(async () => {
    // Fetches aggregated data from FastAPI server
    // URL: process.env.NEXT_PUBLIC_FASTAPI_URL + '/api/aggregated'
    // Updates anchors, navigators, and processes QoD calculations
})

const fetchContracts = useCallback(async () => {
    // Fetches smart contracts from navigator-update API
    // URL: '/api/navigator-update'
    // Updates contracts state with recent transactions
})

// WebSocket Connection
useEffect(() => {
    // Establishes WebSocket connection for real-time updates
    // URL: process.env.NEXT_PUBLIC_FASTAPI_URL?.replace('http', 'ws') + '/ws'
    // Handles real-time device updates and contract notifications
})

// Helper Functions
function getStatusBadge(status: string): JSX.Element
    // Returns styled badge component for device/contract status
    // Variants: success (active), secondary (idle), destructive (failed)

function getBatteryIcon(level?: number): JSX.Element
    // Returns battery icon with visual fill level
    // Green (>50%), yellow (20-50%), red (<20%), gray (unknown)

function getDistanceErrorBadge(error?: number | null): JSX.Element
    // Returns color-coded badge for distance measurement errors
    // Green (<5%), yellow (5-10%), red (>10%), gray (unknown)

function getContractStatusBadge(status: string): JSX.Element
    // Returns styled badge for smart contract status
    // Colors: blue (Pending), yellow (Executing), green (Settled), red (Failed)

function getQuorumBadge(quorum: string): JSX.Element
    // Returns badge for Quality of Data quorum status
    // Green (Pass), red (Fail)

function getQoDBadge(qod: number | null | undefined): JSX.Element
    // Returns Quality of Distance score badge
    // Green (>80), yellow (60-80), red (<60), gray (unknown)

function formatTimeAgo(date: Date): string
    // Formats timestamp as human-readable relative time
    // Examples: "2 minutes ago", "1 hour ago", "3 days ago"

function calculateError(measured: number, from: string, to: string): number
    // Calculates percentage error against ground truth distances
    // Uses GROUND_TRUTH_DISTANCES mapping from FastAPI server
    // Returns: Math.abs((measured - expected) / expected) * 100
```

#### 🔌 Navigator Update API

**API Route Handlers** (`/uwb-navigator-web/app/api/navigator-update/route.ts`)
```typescript
// HTTP Method Handlers
export async function POST(request: NextRequest): Promise<NextResponse>
export async function GET(): Promise<NextResponse>

// Request Interfaces
interface NavigatorCompletionRequest {
    type: "navigator_completed";
    navigator: {
        id: string;                    // UserSession.userId
        name: string;                  // UserSession.displayName
        targetAnchor: string;          // selectedAnchorName
        battery: number;              // Device battery level
        status: string;               // Current status
        connectedAnchors: number;     // Connected anchor count
        distances: {[key: string]: number}; // Distance measurements
    };
    anchor: {
        id: string;                    // Anchor user ID
        name: string;                  // Anchor display name
        destination: string;           // AnchorDestination value
        battery: number;              // Anchor battery level
        connectedNavigators: number;   // Connected navigator count
    };
    timestamp: string;                 // ISO timestamp
    completionLocation?: string;       // Optional completion location
    similarity?: {                     // Optional image similarity data
        score: number;                // Similarity percentage
        model: string;                // AI model used
        verified: boolean;            // Verification status
    };
}

// Response Interfaces
interface PostResponse {
    success: boolean;
    message: string;
    data?: any;
    contract?: SmartContract;          // Generated smart contract
}

interface GetResponse {
    updates: NavigatorCompletionRequest[]; // Recent navigator updates
    contracts: SmartContract[];       // Recent smart contracts
    count: number;                    // Total count
}

// Data Storage
let navigatorUpdates: NavigatorCompletionRequest[] = []  // Max 50 entries
let smartContracts: SmartContract[] = []                 // Max 100 entries

// Smart Contract Generation
function generateSmartContract(data: NavigatorCompletionRequest): SmartContract {
    // Creates smart contract from navigator completion data
    // Generates unique transaction ID
    // Calculates price based on distance and accuracy
    // Sets QoD quorum based on measurement quality
    // Returns complete SmartContract object
}

// POST Handler Logic
async function handleNavigatorCompletion(data: NavigatorCompletionRequest) {
    // 1. Store navigator completion data
    // 2. Generate smart contract
    // 3. Add to contracts array
    // 4. Return success response with contract details
}

// GET Handler Logic
async function handleGetRequest() {
    // 1. Return recent navigator updates
    // 2. Return recent smart contracts
    // 3. Include total count
}
```

#### 🎨 UI Component Library

**Button Component** (`/uwb-navigator-web/components/ui/button.tsx`)
```typescript
// Button Variants Interface
interface ButtonProps extends React.ButtonHTMLAttributes<HTMLButtonElement> {
    variant?: "default" | "destructive" | "outline" | "secondary" | "ghost" | "link"
    size?: "default" | "sm" | "lg" | "icon"
    asChild?: boolean
}

// Main Button Component
const Button = React.forwardRef<HTMLButtonElement, ButtonProps>(
    ({ className, variant = "default", size = "default", asChild = false, ...props }, ref) => {
        // Returns styled button with Tailwind CSS classes
        // Supports all variants and sizes with proper accessibility
    }
)
Button.displayName = "Button"

export { Button, buttonVariants }
```

**Card Components** (`/uwb-navigator-web/components/ui/card.tsx`)
```typescript
// Card Component Family
const Card = React.forwardRef<HTMLDivElement, React.HTMLAttributes<HTMLDivElement>>(
    ({ className, ...props }, ref) => {
        // Main card container with border and background
    }
)

const CardHeader = React.forwardRef<HTMLDivElement, React.HTMLAttributes<HTMLDivElement>>(
    ({ className, ...props }, ref) => {
        // Card header section with padding
    }
)

const CardTitle = React.forwardRef<HTMLParagraphElement, React.HTMLAttributes<HTMLHeadingElement>>(
    ({ className, ...props }, ref) => {
        // Card title with large font weight
    }
)

const CardDescription = React.forwardRef<HTMLParagraphElement, React.HTMLAttributes<HTMLParagraphElement>>(
    ({ className, ...props }, ref) => {
        // Card description with muted text
    }
)

const CardContent = React.forwardRef<HTMLDivElement, React.HTMLAttributes<HTMLDivElement>>(
    ({ className, ...props }, ref) => {
        // Main card content area
    }
)

const CardFooter = React.forwardRef<HTMLDivElement, React.HTMLAttributes<HTMLDivElement>>(
    ({ className, ...props }, ref) => {
        // Card footer with flex layout
    }
)

export { Card, CardHeader, CardFooter, CardTitle, CardDescription, CardContent }
```

#### 🪝 Custom React Hooks

**Toast Hook** (`/uwb-navigator-web/hooks/use-toast.ts`)
```typescript
// Toast State Interface
interface ToasterToast {
    id: string
    title?: React.ReactNode
    description?: React.ReactNode
    action?: ToastActionElement
    variant?: "default" | "destructive"
}

// Toast Hook Return Type
interface UseToastReturn {
    toasts: ToasterToast[]
    toast: (props: Omit<ToasterToast, "id">) => void
    dismiss: (toastId?: string) => void
}

// Main Toast Hook
function useToast(): UseToastReturn {
    // Returns toast management functions and current toast state
    // Handles toast creation, dismissal, and automatic cleanup
}

// Toast Action Functions
function toast({ title, description, variant = "default", action }: ToastProps) {
    // Creates and displays a new toast notification
    // Auto-generates unique ID and manages state updates
}

function dismiss(toastId?: string) {
    // Dismisses specific toast or all toasts if no ID provided
    // Handles smooth removal animations
}

export { useToast, toast, dismiss }
```

**Mobile Detection Hook** (`/uwb-navigator-web/hooks/use-mobile.ts`)
```typescript
// Mobile Detection Hook
function useIsMobile(): boolean {
    // Detects mobile device based on screen width
    // Breakpoint: 768px (md in Tailwind CSS)
    // Returns true for mobile devices, false for desktop
    // Handles responsive design requirements
}

export { useIsMobile }
```

#### 🛠️ Utility Functions

**Class Name Utilities** (`/uwb-navigator-web/lib/utils.ts`)
```typescript
import { clsx, type ClassValue } from "clsx"
import { twMerge } from "tailwind-merge"

// Main Utility Function
function cn(...inputs: ClassValue[]): string {
    // Combines and merges CSS classes using clsx and tailwind-merge
    // Handles conditional classes and Tailwind CSS conflicts
    // Example: cn("px-4", condition && "bg-blue-500", "text-white")
    return twMerge(clsx(inputs))
}

export { cn }
```

#### 🖼️ Image Similarity Service

**Image Analysis** (`/similarity/image_similarity.py`)
```python
# Core Image Processing Functions
def load_image(path: Union[str, bytes, io.BytesIO]) -> Image.Image:
    """Load image from file path, bytes, or BytesIO object"""
    # Handles multiple input formats for flexible image loading
    # Supports PIL Image loading from various sources

def compute_siglip_similarity(gt_path: str, test_path: str, model_name: str = "google/siglip-so400m-patch14-384", device: str = "cpu") -> float:
    """Compute semantic similarity using SigLIP model"""
    # Parameters:
    #   gt_path: Path to ground truth image
    #   test_path: Path to test image
    #   model_name: HuggingFace model identifier
    #   device: Computing device (cpu/cuda)
    # Returns: Similarity score (0.0 to 1.0)

def compute_ssim_similarity(gt_path: str, test_path: str) -> float:
    """Compute structural similarity using SSIM"""
    # Parameters:
    #   gt_path: Path to ground truth image
    #   test_path: Path to test image
    # Returns: SSIM score (0.0 to 1.0)

def calculate_similarity_from_bytes(test_image_bytes: bytes, anchor_destination: str, model_name: str = "google/siglip-so400m-patch14-384") -> float:
    """Main API function for similarity calculation"""
    # Parameters:
    #   test_image_bytes: Image data as bytes
    #   anchor_destination: Target destination name
    #   model_name: AI model to use
    # Returns: Similarity percentage (0-100)
    # Process:
    #   1. Load test image from bytes
    #   2. Find ground truth image for destination
    #   3. Compute SigLIP similarity
    #   4. Compute SSIM similarity
    #   5. Return weighted average as percentage

# Ground Truth Image Mapping
ground_truth_map = {
    "Kitchen": "/path/to/kitchen_ground_truth.png",
    "Meeting Room": "/path/to/meetingRoom_ground_truth.png",
    "Window": "/path/to/window_ground_truth.png",
    # User name mappings for flexibility
    "akshata": "/path/to/kitchen_ground_truth.png",
    "subhavee1": "/path/to/window_ground_truth.png",
    "elena": "/path/to/meetingRoom_ground_truth.png",
}
```

### Available Scripts

```bash
# Development
npm run dev

# Build for production
npm run build

# Start production server
npm start

# Run linting
npm run lint
```

## Troubleshooting

### "Disconnected" Status
- Verify iPhone and computer are on same network
- Check iPhone's IP address hasn't changed
- Ensure UWB Navigator iOS app is running
- Confirm API server started (check iOS app logs)

### No Data Showing
- iOS app must be in Anchor or Navigator mode
- Wait for devices to establish UWB connections
- Check browser console for error messages

### CORS Errors
- API server includes CORS headers by default
- If issues persist, check network firewall settings

## Deployment

### Vercel Deployment

1. Push code to GitHub
2. Import project in Vercel
3. Set environment variable for production iOS device
4. Deploy

### Self-Hosting

1. Build the production bundle:
```bash
npm run build
```

2. Start the production server:
```bash
npm start
```

3. Configure reverse proxy (nginx/Apache) if needed

## Contributing

1. Fork the repository
2. Create feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit changes (`git commit -m 'Add AmazingFeature'`)
4. Push to branch (`git push origin feature/AmazingFeature`)
5. Open Pull Request

## License

MIT License - see LICENSE file for details

## Related Projects

- [UWB Navigator iOS App](https://github.com/subha-v/UWBNavigator) - The iOS app that provides the tracking data

## Support

For issues or questions, please open an issue on GitHub.