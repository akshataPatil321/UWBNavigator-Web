# Function Descriptions - UWBNavigator-Web

## Main Dashboard Functions (app/page.tsx)

### GUARDIANCONSOLE

**Description**
Main React component that renders the comprehensive UWB Navigator dashboard with real-time device monitoring, smart contract visualization, and interactive navigation interface. The component manages state for anchors, navigators, and smart contracts, establishes WebSocket connections for real-time updates, implements periodic HTTP polling for data consistency, and provides search functionality with tabbed navigation for different data views.

**Syntax**
```typescript
export default function GuardianConsole(): JSX.Element
```

**Parameters**
None

**Returns**
JSX.Element - Complete dashboard interface with tabs, cards, search, and real-time data display.

---

### FETCHDATA

**Description**
Asynchronous function that retrieves aggregated device data from the FastAPI server with error handling and state management. The function makes HTTP requests to the aggregation endpoint, processes anchor and navigator data with QoD score calculations, updates React state with parsed information, and handles network errors with user notifications via toast messages.

**Syntax**
```typescript
const fetchData = useCallback(async (): Promise<void>
```

**Parameters**
None

**Returns**
Promise<void> - Updates anchors and navigators state, handles errors with toast notifications.

---

### FETCHCONTRACTS

**Description**
Retrieves recent smart contracts and navigator completion data from the Navigator Update API endpoint for transaction monitoring and analytics. The function queries the local API route, processes contract arrays with timestamp sorting, updates contract state for dashboard display, and maintains a sliding window of recent transactions.

**Syntax**
```typescript
const fetchContracts = useCallback(async (): Promise<void>
```

**Parameters**
None

**Returns**
Promise<void> - Updates contracts state with recent smart contract data.

---

### GETSTATUSBADGE

**Description**
Generates styled badge components for device and contract status display with consistent color coding and text formatting. The function maps status strings to appropriate badge variants (success for active/connected, secondary for idle, destructive for failed states) and returns JSX elements with proper accessibility attributes and visual styling.

**Syntax**
```typescript
function getStatusBadge(status: string): JSX.Element
```

**Parameters**
- **status**: `string` - Status value ("active", "idle", "connected", "disconnected", "Pending", "Executing", "Settled", "Failed")

**Returns**
JSX.Element - Styled Badge component with appropriate variant and text.

---

### GETBATTERYICON

**Description**
Creates visual battery level indicators with color-coded fill levels and responsive design for device health monitoring. The function determines battery status ranges, applies appropriate CSS classes for color coding (green >50%, yellow 20-50%, red <20%, gray unknown), and returns SVG-based battery icons with percentage-based fill animations.

**Syntax**
```typescript
function getBatteryIcon(level?: number): JSX.Element
```

**Parameters**
- **level**: `number?` - Optional battery level percentage (0-100), undefined for unknown status

**Returns**
JSX.Element - SVG battery icon with color-coded fill level and percentage display.

---

### GETDISTANCEERRORBADGE

**Description**
Calculates and displays distance measurement error badges with color-coded accuracy indicators for UWB tracking quality assessment. The function computes percentage errors against ground truth distances, applies color schemes based on accuracy thresholds (green <5%, yellow 5-10%, red >10%), and formats error values with appropriate precision and units.

**Syntax**
```typescript
function getDistanceErrorBadge(error?: number | null): JSX.Element
```

**Parameters**
- **error**: `number | null?` - Distance error percentage, null for unavailable measurements

**Returns**
JSX.Element - Color-coded badge displaying error percentage with accuracy classification.

---

### FORMATTIMEAGO

**Description**
Converts absolute timestamps to human-readable relative time strings for intuitive time display in transaction logs and device status updates. The function calculates time differences, formats intervals in appropriate units (seconds, minutes, hours, days), handles edge cases for very recent or old timestamps, and provides consistent formatting across the dashboard.

**Syntax**
```typescript
function formatTimeAgo(date: Date): string
```

**Parameters**
- **date**: `Date` - Timestamp to convert to relative time format

**Returns**
`string` - Human-readable relative time string ("2 minutes ago", "1 hour ago", "3 days ago").

---

### CALCULATEERROR

**Description**
Computes percentage error between measured UWB distances and ground truth values for accuracy assessment and quality metrics. The function looks up expected distances from the ground truth mapping, performs error calculations with proper handling of zero divisions, applies absolute value for error magnitude, and returns percentage values for badge display and analytics.

**Syntax**
```typescript
function calculateError(measured: number, from: string, to: string): number
```

**Parameters**
- **measured**: `number` - UWB measured distance in meters
- **from**: `string` - Source anchor destination name
- **to**: `string` - Target anchor destination name

**Returns**
`number` - Percentage error between measured and expected distance values.

---

## Navigator Update API Functions (app/api/navigator-update/route.ts)

### POST

**Description**
Handles navigator completion notifications from iOS devices and generates smart contracts for blockchain transaction recording. The function receives completion payloads with navigator and anchor data, validates input parameters, creates unique transaction identifiers, calculates prices based on distance accuracy, determines QoD quorum status, stores contracts in memory arrays, and returns success responses with contract details.

**Syntax**
```typescript
export async function POST(request: NextRequest): Promise<NextResponse>
```

**Parameters**
- **request**: `NextRequest` - HTTP request containing NavigatorCompletionRequest payload in JSON format

**Returns**
Promise<NextResponse> - JSON response with success status, message, and generated smart contract data.

---

### GET

**Description**
Retrieves recent navigator updates and smart contracts for dashboard consumption and analytics display. The function returns stored navigator completion data, provides recent smart contract arrays with timestamp ordering, includes count metadata for pagination support, and maintains sliding window storage with automatic cleanup of old entries.

**Syntax**
```typescript
export async function GET(): Promise<NextResponse>
```

**Parameters**
None

**Returns**
Promise<NextResponse> - JSON response containing recent updates, contracts, and count metadata.

---

### GENERATESMARTCONTRACT

**Description**
Creates blockchain-ready smart contract objects from navigator completion data with automated pricing, quorum determination, and transaction ID generation. The function processes navigator and anchor information, calculates service prices based on distance accuracy and battery levels, determines QoD quorum pass/fail status, generates unique transaction identifiers with timestamp and random components, and structures complete contract objects for storage.

**Syntax**
```typescript
function generateSmartContract(data: NavigatorCompletionRequest): SmartContract
```

**Parameters**
- **data**: `NavigatorCompletionRequest` - Complete navigation completion data including navigator, anchor, and timestamp information

**Returns**
SmartContract - Fully structured smart contract object with transaction ID, pricing, status, and metadata.

---

## UI Component Functions

### BUTTON

**Description**
Reusable button component with multiple variants and sizes for consistent interface design and accessibility compliance. The component supports default, destructive, outline, secondary, ghost, and link variants with configurable sizes (default, small, large, icon), implements proper forwarding refs for form integration, and provides Tailwind CSS styling with hover and focus states.

**Syntax**
```typescript
const Button = React.forwardRef<HTMLButtonElement, ButtonProps>
```

**Parameters**
- **className**: `string?` - Additional CSS classes for custom styling
- **variant**: `ButtonVariant?` - Button style variant (default, destructive, outline, secondary, ghost, link)
- **size**: `ButtonSize?` - Button size (default, sm, lg, icon)
- **asChild**: `boolean?` - Render as child component using Radix Slot
- **...props**: `React.ButtonHTMLAttributes<HTMLButtonElement>` - Standard button HTML attributes

**Returns**
React.ForwardRefExoticComponent - Styled button component with forwarded ref and accessibility features.

---

### CARD

**Description**
Flexible card container component family for consistent content layout and visual hierarchy throughout the dashboard interface. The component family includes Card (main container), CardHeader (title section), CardTitle (heading element), CardDescription (subtitle text), CardContent (main content area), and CardFooter (action area) with coordinated styling and responsive design.

**Syntax**
```typescript
const Card = React.forwardRef<HTMLDivElement, React.HTMLAttributes<HTMLDivElement>>
```

**Parameters**
- **className**: `string?` - Additional CSS classes for custom styling
- **...props**: `React.HTMLAttributes<HTMLDivElement>` - Standard div HTML attributes

**Returns**
React.ForwardRefExoticComponent - Styled card component with border, background, and shadow styling.

---

## Custom Hook Functions

### USETOAST

**Description**
Custom React hook for centralized toast notification management with automatic dismissal, queuing, and state synchronization across components. The hook provides functions for creating toasts with titles and descriptions, managing multiple simultaneous notifications, implementing automatic dismissal timers, and maintaining toast state with useReducer for complex state transitions.

**Syntax**
```typescript
function useToast(): UseToastReturn
```

**Parameters**
None

**Returns**
UseToastReturn - Object containing toasts array, toast creation function, and dismiss function for notification management.

---

### TOAST

**Description**
Creates and displays toast notifications with configurable content, variants, and automatic dismissal behavior for user feedback and error reporting. The function generates unique toast identifiers, adds notifications to the global toast state, sets automatic dismissal timers (5 seconds default), supports custom actions and variants, and integrates with the global toast management system.

**Syntax**
```typescript
function toast(props: ToastProps): void
```

**Parameters**
- **title**: `React.ReactNode?` - Optional toast title content
- **description**: `React.ReactNode?` - Optional toast description content
- **variant**: `ToastVariant?` - Toast style variant (default or destructive)
- **action**: `ToastActionElement?` - Optional action button for user interaction

**Returns**
void - Adds toast to global state and triggers display with automatic dismissal.

---

### USEISMOBILE

**Description**
Custom React hook for responsive design that detects mobile device breakpoints using media queries for adaptive UI components. The hook monitors screen width changes, implements the standard 768px breakpoint for mobile detection, provides boolean return values for conditional rendering, and updates automatically on window resize events.

**Syntax**
```typescript
function useIsMobile(): boolean
```

**Parameters**
None

**Returns**
`boolean` - True for mobile devices (screen width < 768px), false for desktop and tablet devices.

---

## Utility Functions

### CN

**Description**
Utility function for combining and merging CSS class names with Tailwind CSS conflict resolution and conditional class application. The function uses clsx for conditional class handling, applies tailwind-merge for conflict resolution, enables dynamic styling based on component state, and provides type-safe class name composition for maintainable styling.

**Syntax**
```typescript
function cn(...inputs: ClassValue[]): string
```

**Parameters**
- **...inputs**: `ClassValue[]` - Variable number of class value inputs including strings, objects, arrays, and conditional expressions

**Returns**
`string` - Merged and deduplicated CSS class name string with Tailwind conflicts resolved.

---

## Image Similarity Functions (similarity/image_similarity.py)

### LOAD_IMAGE

**Description**
Loads images from various input sources including file paths, byte arrays, and BytesIO objects for flexible image processing in similarity calculations. The function handles multiple input formats, validates image data integrity, applies error handling for corrupted files, converts formats as needed for processing, and returns PIL Image objects for analysis.

**Syntax**
```python
def load_image(path: Union[str, bytes, io.BytesIO]) -> Image.Image
```

**Parameters**
- **path**: `Union[str, bytes, io.BytesIO]` - Input source - file path string, image bytes, or BytesIO stream

**Returns**
`Image.Image` - PIL Image object ready for similarity analysis and processing.

---

### COMPUTE_SIGLIP_SIMILARITY

**Description**
Calculates semantic similarity between test and ground truth images using Google's SigLIP vision-language model for location verification. The function loads the pre-trained SigLIP model, extracts visual features from both images, computes cosine similarity between feature vectors, applies normalization to 0-1 range, and provides semantic understanding beyond pixel-level comparison.

**Syntax**
```python
def compute_siglip_similarity(gt_path: str, test_path: str, model_name: str = "google/siglip-so400m-patch14-384", device: str = "cpu") -> float
```

**Parameters**
- **gt_path**: `str` - File path to the ground truth reference image
- **test_path**: `str` - File path to the test image for comparison
- **model_name**: `str` - HuggingFace model identifier for SigLIP model (default: google/siglip-so400m-patch14-384)
- **device**: `str` - Computing device for model inference (cpu or cuda)

**Returns**
`float` - Semantic similarity score between 0.0 and 1.0, where 1.0 indicates identical semantic content.

---

### COMPUTE_SSIM_SIMILARITY

**Description**
Computes Structural Similarity Index (SSIM) between images for pixel-level structural comparison complementing semantic analysis. The function converts images to grayscale for processing, applies SSIM algorithm with standard parameters, measures luminance, contrast, and structure similarities, provides pixel-accurate comparison metrics, and returns normalized similarity scores.

**Syntax**
```python
def compute_ssim_similarity(gt_path: str, test_path: str) -> float
```

**Parameters**
- **gt_path**: `str` - File path to the ground truth reference image
- **test_path**: `str` - File path to the test image for comparison

**Returns**
`float` - SSIM similarity score between 0.0 and 1.0, where 1.0 indicates identical structural content.

---

### CALCULATE_SIMILARITY_FROM_BYTES

**Description**
Main API function that processes image bytes and calculates combined similarity scores for navigation verification using both semantic and structural analysis. The function loads test images from byte data, performs ground truth lookups for anchor destinations, computes both SigLIP and SSIM similarities, applies weighted averaging for combined scores, and returns percentage similarity for threshold-based verification.

**Syntax**
```python
def calculate_similarity_from_bytes(test_image_bytes: bytes, anchor_destination: str, model_name: str = "google/siglip-so400m-patch14-384") -> float
```

**Parameters**
- **test_image_bytes**: `bytes` - Image data as bytes from camera capture or file upload
- **anchor_destination**: `str` - Target destination name for ground truth image lookup ("Kitchen", "Meeting Room", "Window")
- **model_name**: `str` - AI model identifier for semantic analysis (default: google/siglip-so400m-patch14-384)

**Returns**
`float` - Combined similarity percentage (0-100) using weighted average of SigLIP (70%) and SSIM (30%) scores.