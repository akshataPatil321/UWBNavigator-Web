# Data Flow Diagram - UWBNavigator-Web

## System Overview Data Flow

```
┌─────────────────┐    ┌──────────────────┐    ┌─────────────────┐
│   FastAPI       │    │   Next.js Web    │    │   Navigator     │
│   Aggregation   │◄──►│   Dashboard      │◄──►│   Update API    │
│   Server        │    │   (Frontend)     │    │   (Backend)     │
└─────────────────┘    └──────────────────┘    └─────────────────┘
         │                        │                        │
         ▼                        ▼                        ▼
┌─────────────────┐    ┌──────────────────┐    ┌─────────────────┐
│   iOS Devices   │    │   WebSocket      │    │   Smart Contract│
│   (UWB Data)    │    │   Real-time      │    │   Generation    │
└─────────────────┘    └──────────────────┘    └─────────────────┘
         │                        │                        │
         ▼                        ▼                        ▼
┌─────────────────┐    ┌──────────────────┐    ┌─────────────────┐
│   Bonjour/mDNS  │    │   Browser Client │    │   Image         │
│   Discovery     │    │   State          │    │   Similarity    │
└─────────────────┘    └──────────────────┘    └─────────────────┘
```

## Detailed Data Flow Components

### 1. HTTP Polling Data Flow

```
Browser → setInterval(1000ms) → fetchData()
                                     ↓
fetch(FASTAPI_URL + '/api/aggregated') → FastAPI Server
                                     ↓
FastAPI Response → JSON Parse → Data Processing
                                     ↓
                              State Updates
                                     ↓
                              React Re-render
                                     ↓
                              UI Updates
```

**Data Structure Flow:**
```typescript
// FastAPI Response
{
    "anchors": [
        {
            "id": "user123",
            "name": "Window Anchor",
            "destination": "window",
            "battery": 92,
            "status": "connected",
            "connectedNavigators": 2,
            "qod": 85,
            "navigatorDistances": [...],
            "anchorConnections": [...]
        }
    ],
    "navigators": [
        {
            "id": "user456",
            "name": "Navigator Device",
            "targetAnchor": "Window Anchor",
            "battery": 78,
            "status": "active",
            "connectedAnchors": 3,
            "distances": {...},
            "qod": 92
        }
    ],
    "metadata": {
        "totalDevices": 5,
        "onlineDevices": 4,
        "lastUpdate": "2025-01-04T12:00:00Z"
    }
}
                ↓
// React State Update
setAnchors(response.anchors)
setNavigators(response.navigators)
setLastUpdate(response.metadata.lastUpdate)
                ↓
// UI Rendering
anchors.map(anchor => <AnchorCard key={anchor.id} {...anchor} />)
navigators.map(navigator => <NavigatorCard key={navigator.id} {...navigator} />)
```

### 2. WebSocket Real-time Data Flow

```
Component Mount → useEffect → WebSocket Connection
                                     ↓
WebSocket('ws://localhost:8000/ws') → FastAPI WebSocket
                                     ↓
WebSocket.onmessage → Message Handler → JSON Parse
                                     ↓
Message Type Detection → State Updates → UI Updates
                                     ↓
Connection Lost → Auto-reconnection → Resume Updates
```

**WebSocket Message Types:**
```typescript
// Device Update Message
{
    "type": "device_update",
    "timestamp": "2025-01-04T12:00:00Z",
    "data": {
        "anchors": [...],
        "navigators": [...],
        "metadata": {...}
    }
}

// Smart Contract Message
{
    "type": "smart_contract",
    "timestamp": "2025-01-04T12:00:00Z",
    "contract": {
        "txId": "tx_1704369600_abc123",
        "robotId": "user456",
        "status": "Pending",
        "price": 150,
        "qodQuorum": "Pass"
    }
}

// Connection Status Message
{
    "type": "connection_status",
    "deviceId": "user123",
    "status": "connected" | "disconnected",
    "timestamp": "2025-01-04T12:00:00Z"
}
```

### 3. Navigator Completion Data Flow

```
iOS Navigator App → HTTP POST → Next.js API Route
                                     ↓
POST /api/navigator-update → request.json() → Data Validation
                                     ↓
NavigatorCompletionRequest → generateSmartContract()
                                     ↓
SmartContract Object → navigatorUpdates.push() → smartContracts.push()
                                     ↓
Success Response → iOS App → Smart Contract Created
                                     ↓
GET /api/navigator-update → Return Recent Data → Dashboard Updates
```

**Navigator Completion Request:**
```typescript
interface NavigatorCompletionRequest {
    type: "navigator_completed";
    navigator: {
        id: string;                    // "user456"
        name: string;                  // "Navigator Device"
        targetAnchor: string;          // "Window Anchor"
        battery: number;              // 78
        status: string;               // "active"
        connectedAnchors: number;     // 3
        distances: {[key: string]: number}; // {"anchor1": 1.2, "anchor2": 2.8}
    };
    anchor: {
        id: string;                    // "user123"
        name: string;                  // "Window Anchor"
        destination: string;           // "window"
        battery: number;              // 92
        connectedNavigators: number;   // 2
    };
    timestamp: string;                 // "2025-01-04T12:00:00Z"
    completionLocation?: string;       // Optional completion location
    similarity?: {                     // Optional image similarity data
        score: number;                // 87.5
        model: string;                // "google/siglip-so400m-patch14-384"
        verified: boolean;            // true
    };
}
                ↓
// Smart Contract Generation
function generateSmartContract(data: NavigatorCompletionRequest): SmartContract {
    return {
        txId: `tx_${Date.now()}_${Math.random().toString(36).substr(2, 9)}`,
        robotId: data.navigator.id,
        anchors: [data.anchor.destination],
        anchorPhone: data.anchor.name,
        asset: "Navigation Service",
        price: calculatePrice(data.navigator.distances, data.similarity?.score),
        currency: "credits",
        status: "Pending",
        qodQuorum: determineQuorum(data.navigator, data.anchor),
        timestamp: new Date(data.timestamp),
        dop: calculateDOP(data.navigator.connectedAnchors),
        minAnchors: 2,
        actualAnchors: data.navigator.connectedAnchors,
        navigatorId: data.navigator.id
    }
}
```

### 4. Search and Filter Data Flow

```
User Input → Search Field → onChange Event → setSearchTerm()
                                                     ↓
React State Update → useMemo Dependencies → Recalculation
                                                     ↓
filteredAnchors = anchors.filter(anchor =>
    anchor.name.toLowerCase().includes(searchTerm.toLowerCase()) ||
    anchor.destination.toLowerCase().includes(searchTerm.toLowerCase()) ||
    anchor.id.toLowerCase().includes(searchTerm.toLowerCase())
)
                                                     ↓
UI Re-render → Filtered Results Display → Real-time Search
```

**Filter Logic Flow:**
```typescript
// Search Term Processing
const searchTerm = "kitchen"
                ↓
// Case-insensitive matching
const filteredAnchors = useMemo(() => {
    if (!searchTerm.trim()) return anchors;

    return anchors.filter(anchor =>
        anchor.name.toLowerCase().includes(searchTerm.toLowerCase()) ||
        anchor.destination.toLowerCase().includes(searchTerm.toLowerCase()) ||
        anchor.id.toLowerCase().includes(searchTerm.toLowerCase())
    );
}, [anchors, searchTerm]);
                ↓
// Results: [{ name: "Kitchen Anchor", destination: "kitchen", ... }]
```

### 5. Tab Navigation Data Flow

```
User Click → Tab Button → onClick Handler → setSelectedTab()
                                                     ↓
React State Update → Conditional Rendering → Tab Content Switch
                                                     ↓
{selectedTab === "anchors" && <AnchorsTab />}
{selectedTab === "navigators" && <NavigatorsTab />}
{selectedTab === "contracts" && <ContractsTab />}
                                                     ↓
Content-specific Data Filtering → Component Rendering
```

### 6. Battery Visualization Data Flow

```
Device Battery Level → iOS App → API Response → Frontend Processing
                                                       ↓
batteryLevel: 78 → getBatteryIcon(78) → Icon Selection
                                                       ↓
Battery Level Ranges:
- level > 50: Green battery icon
- level 20-50: Yellow battery icon
- level < 20: Red battery icon
- level undefined: Gray battery icon
                                                       ↓
<div className="battery-icon battery-green">
    {/* SVG battery icon with fill level */}
</div>
```

### 7. Distance Error Calculation Data Flow

```
UWB Measured Distance → Error Calculation → Badge Generation
                                    ↓
calculateError(measured: 1.5, from: "window", to: "kitchen")
                                    ↓
Ground Truth Lookup:
GROUND_TRUTH_DISTANCES["Window-Kitchen"] = 10.287 meters
                                    ↓
Error Calculation:
percentageError = Math.abs((1.5 - 10.287) / 10.287) * 100 = 85.4%
                                    ↓
Badge Color Selection:
- error < 5%: Green badge
- error 5-10%: Yellow badge
- error > 10%: Red badge
- error null/undefined: Gray badge
                                    ↓
<Badge variant="destructive">85.4% Error</Badge>
```

### 8. Quality of Distance (QoD) Data Flow

```
Device Measurements → QoD Calculation → Badge Display
                                ↓
QoD Score Calculation (FastAPI):
qodScore = (accuracyScore * 0.9) + (batteryLevel * 0.1)
accuracyScore = max(0, 100 - distanceErrorPercentage)
                                ↓
QoD Score Ranges:
- qod > 80: Green "Excellent" badge
- qod 60-80: Yellow "Good" badge
- qod < 60: Red "Poor" badge
- qod null/undefined: Gray "Unknown" badge
                                ↓
UI Display:
<Badge variant="success">QoD: 92 (Excellent)</Badge>
```

### 9. Image Similarity Integration Data Flow

```
iOS Camera → Image Capture → Base64 Encoding → HTTP POST
                                                     ↓
Similarity Server → Image Processing → SigLIP + SSIM Analysis
                                                     ↓
Similarity Score → Navigator Update API → Smart Contract Enhancement
                                                     ↓
Enhanced Contract → Dashboard Display → Verification Status
```

**Image Similarity Processing:**
```python
# Input: Base64 image data
test_image_bytes = base64.decode(image_data)
                ↓
# Ground truth lookup
ground_truth_path = ground_truth_map[anchor_destination]
                ↓
# Similarity calculations
siglip_score = compute_siglip_similarity(ground_truth_path, test_image)
ssim_score = compute_ssim_similarity(ground_truth_path, test_image)
                ↓
# Combined score
similarity_percentage = (siglip_score * 0.7 + ssim_score * 0.3) * 100
                ↓
# Output: 87.5% similarity
{
    "similarity_percentage": 87.5,
    "verified": true,
    "model_used": "google/siglip-so400m-patch14-384",
    "timestamp": "2025-01-04T12:00:00Z"
}
```

### 10. Error Handling Data Flow

```
API Request → Network Error → Error State Update → UI Error Display
                     ↓
fetch() throws → catch block → setError() → Toast Notification
                     ↓
Error Types:
- Network errors: "Failed to connect to server"
- Timeout errors: "Request timed out"
- Parse errors: "Invalid response format"
- WebSocket errors: "Real-time connection lost"
                     ↓
User Notification:
toast({
    title: "Connection Error",
    description: "Failed to fetch device data. Retrying...",
    variant: "destructive"
})
                     ↓
Automatic Retry → Exponential Backoff → Success Recovery
```

### 11. Component State Synchronization Data Flow

```
Global State Changes → useEffect Dependencies → Local State Updates
                                                        ↓
anchors state update → filteredAnchors recalculation → UI re-render
navigators state update → filteredNavigators recalculation → UI re-render
contracts state update → filteredContracts recalculation → UI re-render
                                                        ↓
Statistics Calculation:
totalDevices = anchors.length + navigators.length
onlineDevices = anchors.filter(a => a.status === "connected").length +
                navigators.filter(n => n.status === "active").length
averageQoD = devices.reduce((sum, device) => sum + device.qod, 0) / devices.length
                                                        ↓
Statistics Display Update → Dashboard Header Refresh
```

### 12. Real-time Update Propagation Flow

```
iOS Device State Change → APIServer HTTP → FastAPI Polling → Web Dashboard
                                                     ↓
Alternative Path: iOS Device → WebSocket → Immediate Update
                                                     ↓
State Reconciliation:
- HTTP polling: Consistent but delayed (1-second intervals)
- WebSocket: Immediate but may miss messages
- Hybrid approach: WebSocket for real-time + HTTP for consistency
                                                     ↓
UI Update Strategy:
1. WebSocket message → Immediate state update
2. HTTP poll → Validate and reconcile state
3. Conflict resolution → Latest timestamp wins
```

This comprehensive data flow diagram shows how information moves through the entire web dashboard system, from FastAPI server integration through React state management to real-time UI updates and user interactions.