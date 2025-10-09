# Function Call Hierarchy Diagram - UWBNavigator-Web

## Main Application Hierarchy

```
Next.js App Router
├── app/layout.tsx (RootLayout)
│   ├── Metadata configuration
│   ├── HTML structure setup
│   └── Analytics integration
│
└── app/page.tsx (GuardianConsole)
    ├── State Management
    │   ├── useState hooks (anchors, navigators, contracts, search, tabs)
    │   ├── useCallback hooks (fetchData, fetchContracts)
    │   └── useEffect hooks (data fetching, WebSocket, intervals)
    │
    ├── Data Fetching Flow
    │   ├── fetchData()
    │   │   ├── fetch(FASTAPI_URL + '/api/aggregated')
    │   │   ├── processAnchorData()
    │   │   ├── processNavigatorData()
    │   │   └── setAnchors/setNavigators()
    │   │
    │   └── fetchContracts()
    │       ├── fetch('/api/navigator-update')
    │       └── setContracts()
    │
    ├── WebSocket Connection
    │   ├── WebSocket(WS_URL + '/ws')
    │   ├── onmessage handler
    │   ├── automatic reconnection
    │   └── real-time updates
    │
    ├── UI Component Rendering
    │   ├── Header Section
    │   ├── Statistics Cards
    │   ├── Tabs Component
    │   │   ├── Anchors Tab
    │   │   │   ├── Anchor Cards
    │   │   │   ├── Navigator Distance Lists
    │   │   │   └── Anchor Connection Lists
    │   │   ├── Navigators Tab
    │   │   │   ├── Navigator Cards
    │   │   │   └── Distance Measurements
    │   │   └── Smart Contracts Tab
    │   │       ├── Contract Cards
    │   │       └── Transaction Details
    │   │
    │   └── Search and Filter
    │       ├── Search Input
    │       └── Filtered Results
    │
    └── Helper Functions
        ├── getStatusBadge()
        ├── getBatteryIcon()
        ├── getDistanceErrorBadge()
        ├── getContractStatusBadge()
        ├── getQuorumBadge()
        ├── getQoDBadge()
        ├── formatTimeAgo()
        └── calculateError()
```

## API Route Hierarchy

```
app/api/navigator-update/route.ts
├── POST Handler
│   ├── request.json()
│   ├── Input Validation
│   ├── Data Processing
│   │   ├── Store Navigator Update
│   │   ├── generateSmartContract()
│   │   │   ├── Generate Transaction ID
│   │   │   ├── Calculate Price
│   │   │   ├── Determine QoD Quorum
│   │   │   └── Create Contract Object
│   │   └── Store Smart Contract
│   └── Response Generation
│       ├── Success Response
│       └── Error Handling
│
└── GET Handler
    ├── Retrieve Recent Updates
    ├── Retrieve Recent Contracts
    └── Return Aggregated Data
        ├── updates: NavigatorCompletionRequest[]
        ├── contracts: SmartContract[]
        └── count: number
```

## Component Library Hierarchy

```
components/ui/
├── button.tsx
│   ├── ButtonProps Interface
│   ├── buttonVariants (cva)
│   ├── Button Component (forwardRef)
│   └── Export { Button, buttonVariants }
│
├── card.tsx
│   ├── Card (forwardRef)
│   ├── CardHeader (forwardRef)
│   ├── CardTitle (forwardRef)
│   ├── CardDescription (forwardRef)
│   ├── CardContent (forwardRef)
│   └── CardFooter (forwardRef)
│
├── badge.tsx
│   ├── BadgeProps Interface
│   ├── badgeVariants (cva)
│   └── Badge Component (forwardRef)
│
├── input.tsx
│   ├── InputProps Interface
│   └── Input Component (forwardRef)
│
├── tabs.tsx
│   ├── TabsList (forwardRef)
│   ├── TabsTrigger (forwardRef)
│   └── TabsContent (forwardRef)
│
└── toast.tsx
    ├── ToastProps Interface
    ├── ToastAction Component
    ├── ToastClose Component
    ├── ToastTitle Component
    ├── ToastDescription Component
    └── Toast Component (forwardRef)
```

## Custom Hooks Hierarchy

```
hooks/
├── use-toast.ts
│   ├── ToasterToast Interface
│   ├── State Management (useReducer)
│   ├── toastTimeouts (Map)
│   ├── useToast Hook
│   │   ├── dispatch function
│   │   ├── toast function
│   │   │   ├── Generate unique ID
│   │   │   ├── Add toast to state
│   │   │   └── Set auto-dismiss timer
│   │   └── dismiss function
│   │       ├── Remove specific toast
│   │       └── Clear timeout
│   └── Export { useToast, toast, dismiss }
│
└── use-mobile.ts
    ├── useMediaQuery implementation
    ├── Breakpoint detection (768px)
    └── Return boolean (isMobile)
```

## Data Processing Flow

```
Data Ingestion
├── FastAPI Server Polling
│   ├── HTTP GET requests (1-second intervals)
│   ├── Response parsing
│   └── State updates
│
├── WebSocket Real-time Updates
│   ├── Connection establishment
│   ├── Message parsing
│   ├── State synchronization
│   └── Reconnection handling
│
└── Navigator Update API
    ├── POST data reception
    ├── Smart contract generation
    ├── Data storage
    └── Response formatting
```

## State Management Hierarchy

```
React State Flow
├── Local State (useState)
│   ├── anchors: Anchor[]
│   ├── navigators: Navigator[]
│   ├── contracts: SmartContract[]
│   ├── searchTerm: string
│   ├── selectedTab: string
│   ├── isLoading: boolean
│   └── error: string | null
│
├── Derived State (useMemo)
│   ├── filteredAnchors
│   ├── filteredNavigators
│   ├── filteredContracts
│   └── statistics
│
└── Side Effects (useEffect)
    ├── Initial data fetch
    ├── WebSocket connection
    ├── Polling interval
    ├── Cleanup on unmount
    └── Error handling
```

## Image Similarity Service Hierarchy

```
similarity/image_similarity.py
├── Image Loading Functions
│   ├── load_image()
│   │   ├── Path validation
│   │   ├── Format detection
│   │   └── PIL Image creation
│   │
│   └── Image preprocessing
│       ├── Resize operations
│       ├── Format conversion
│       └── Error handling
│
├── Similarity Calculation Functions
│   ├── compute_siglip_similarity()
│   │   ├── Model loading
│   │   ├── Feature extraction
│   │   ├── Similarity computation
│   │   └── Score normalization
│   │
│   ├── compute_ssim_similarity()
│   │   ├── Grayscale conversion
│   │   ├── SSIM calculation
│   │   └── Score formatting
│   │
│   └── calculate_similarity_from_bytes()
│       ├── Bytes to image conversion
│       ├── Ground truth lookup
│       ├── Combined similarity scoring
│       └── Percentage calculation
│
└── Ground Truth Management
    ├── ground_truth_map dictionary
    ├── Path resolution
    ├── Image caching
    └── Fallback handling
```

## Error Handling Hierarchy

```
Error Management
├── API Error Handling
│   ├── HTTP status code checking
│   ├── Response validation
│   ├── Network error handling
│   └── Timeout management
│
├── Data Validation
│   ├── Type checking
│   ├── Required field validation
│   ├── Range validation
│   └── Format validation
│
├── UI Error Display
│   ├── Toast notifications
│   ├── Error boundaries
│   ├── Loading states
│   └── Fallback content
│
└── WebSocket Error Handling
    ├── Connection failures
    ├── Message parsing errors
    ├── Automatic reconnection
    └── Graceful degradation
```

## Utility Functions (Listed Separately)

### lib/utils.ts
- `cn(...inputs: ClassValue[]): string` - Class name merging utility

### Helper Functions in GuardianConsole
- `getStatusBadge(status: string): JSX.Element` - Status badge generator
- `getBatteryIcon(level?: number): JSX.Element` - Battery visualization
- `getDistanceErrorBadge(error?: number | null): JSX.Element` - Error indicator
- `getContractStatusBadge(status: string): JSX.Element` - Contract status display
- `getQuorumBadge(quorum: string): JSX.Element` - QoD quorum indicator
- `getQoDBadge(qod: number | null | undefined): JSX.Element` - Quality badge
- `formatTimeAgo(date: Date): string` - Relative time formatting
- `calculateError(measured: number, from: string, to: string): number` - Error calculation

### Navigator Update API Utilities
- `generateSmartContract(data: NavigatorCompletionRequest): SmartContract` - Contract generation
- `validateNavigatorData(data: any): boolean` - Input validation
- `formatResponse(success: boolean, message: string, data?: any): NextResponse` - Response formatting

### Image Similarity Utilities
- `validate_image_format(image_path: str): bool` - Format validation
- `resize_image(image: Image, max_size: tuple): Image` - Image resizing
- `cache_ground_truth_images(): dict` - Image caching
- `normalize_similarity_score(score: float): float` - Score normalization

This hierarchy shows the complete call structure for the web application, from Next.js routing through React component rendering, state management, API integration, and utility functions, with clear separation between core application logic and utility functions as requested.