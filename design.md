# Design Document: Kisan-Mitra

## Overview

Kisan-Mitra is a multimodal agronomist agent designed as a mobile-first application for Indian farmers. The system employs a hybrid edge-cloud architecture where critical functions like disease detection operate offline using TensorFlow Lite models, while advanced features leverage AWS cloud services when connectivity is available.

The architecture follows a five-phase development approach, with each phase building upon the previous one to create a comprehensive agricultural assistance platform. The system prioritizes offline functionality, low resource consumption, and multilingual support to serve farmers across diverse technological and geographical contexts in India.

## Architecture

### High-Level Architecture

```mermaid
graph TB
    subgraph "Mobile Device (Edge)"
        MA[Mobile App]
        CV[Computer Vision Module]
        TFL[TensorFlow Lite Models]
        LC[Local Cache]
        VA[Voice Assistant]
    end
    
    subgraph "AWS Cloud Infrastructure"
        subgraph "API Gateway & Lambda"
            AG[API Gateway]
            AL[Advisory Lambda]
            PL[Price Lambda]
            OL[ONDC Lambda]
        end
        
        subgraph "AI Services"
            BR[Bedrock Claude 3.5]
            LS[Location Service]
        end
        
        subgraph "Data Layer"
            DD[DynamoDB]
            KDF[Kinesis Data Firehose]
            S3[S3 Storage]
        end
        
        subgraph "Analytics & Alerts"
            QS[QuickSight]
            PN[Pinpoint]
        end
    end
    
    subgraph "External Services"
        BH[Bhashini API]
        EN[e-NAM API]
        AM[Agmarknet API]
        ON[ONDC Network]
    end
    
    MA --> CV
    CV --> TFL
    MA --> LC
    MA --> VA
    
    MA --> AG
    AG --> AL
    AG --> PL
    AG --> OL
    
    AL --> BR
    AL --> LS
    PL --> DD
    OL --> ON
    
    MA --> BH
    PL --> EN
    PL --> AM
    
    DD --> KDF
    KDF --> QS
    QS --> PN
```

### Edge Computing Layer

The mobile application serves as the primary edge computing platform, hosting TensorFlow Lite models for offline disease detection. The edge layer includes:

- **Disease Detection Engine**: MobileNetV3-Small or EfficientNet-Lite0 models optimized for crop disease classification
- **Local Data Cache**: SQLite database for storing recent advisories, price data, and user preferences
- **Voice Processing**: Local voice activity detection with Bhashini API integration for speech recognition
- **Offline Queue**: Request queuing system for actions requiring cloud connectivity

### Cloud Infrastructure Layer

AWS serverless architecture provides scalable backend services:

- **API Gateway**: RESTful API endpoints with request throttling and authentication
- **Lambda Functions**: Serverless compute for advisory generation, price analysis, and ONDC integration
- **Amazon Bedrock**: Claude 3.5 Sonnet for context-aware agricultural advisory generation
- **DynamoDB**: Geospatial data storage for market prices and farmer community data
- **Kinesis Data Firehose**: Real-time data streaming for pest prediction analytics

## Components and Interfaces

### Mobile Application Components

#### Disease Detection Module
```typescript
interface DiseaseDetector {
  detectDisease(imageData: ImageData): Promise<DetectionResult>;
  getConfidenceThreshold(): number;
  updateModel(modelPath: string): Promise<boolean>;
}

interface DetectionResult {
  diseaseId: string;
  diseaseName: string;
  confidence: number;
  affectedArea: BoundingBox;
  recommendations: string[];
}
```

#### Advisory Engine Interface
```typescript
interface AdvisoryEngine {
  generateAdvice(context: AdvisoryContext): Promise<Advisory>;
  getCachedAdvice(diseaseId: string, locationId: string): Advisory | null;
  filterBannedSubstances(recommendations: Treatment[]): Treatment[];
}

interface AdvisoryContext {
  disease: DetectionResult;
  location: GeoLocation;
  weather: WeatherData;
  cropType: string;
  farmSize: number;
  soilType?: string;
}
```

#### Price Discovery Interface
```typescript
interface PriceDiscoveryAgent {
  findBestMarkets(crop: string, location: GeoLocation, quantity: number): Promise<MarketOption[]>;
  calculateNetProfit(price: number, quantity: number, distance: number): number;
  updatePriceData(): Promise<void>;
}

interface MarketOption {
  marketId: string;
  marketName: string;
  price: number;
  distance: number;
  transportCost: number;
  netProfit: number;
  lastUpdated: Date;
}
```

#### Voice Assistant Interface
```typescript
interface VoiceAssistant {
  processVoiceCommand(audioData: AudioBuffer): Promise<VoiceCommand>;
  synthesizeSpeech(text: string, language: string): Promise<AudioBuffer>;
  getAvailableLanguages(): string[];
}

interface VoiceCommand {
  intent: string;
  entities: Record<string, any>;
  confidence: number;
  language: string;
}
```

### Cloud Service Components

#### AWS Lambda Functions

**Advisory Lambda Function**
- Integrates with Amazon Bedrock Claude 3.5 Sonnet
- Processes disease detection results with contextual data
- Applies safety filters for banned agricultural substances
- Caches responses in DynamoDB for offline access

**Price Discovery Lambda Function**
- Queries e-NAM and Agmarknet APIs for current market prices
- Performs geospatial queries on DynamoDB for nearby markets
- Calculates transportation costs using distance and fuel price APIs
- Ranks markets by net profit potential

**ONDC Integration Lambda Function**
- Implements Beckn Protocol as Buyer App (BAP)
- Searches agricultural input suppliers on ONDC network
- Handles product catalog queries and order management
- Processes payments through ONDC-compliant gateways

#### Data Storage Schema

**DynamoDB Tables**

Market Data Table:
```json
{
  "PK": "MARKET#<market_id>",
  "SK": "PRICE#<crop_type>#<date>",
  "GSI1PK": "GEO#<geohash>",
  "GSI1SK": "MARKET#<market_id>",
  "marketName": "string",
  "location": {
    "latitude": "number",
    "longitude": "number"
  },
  "cropType": "string",
  "price": "number",
  "quantity": "number",
  "lastUpdated": "timestamp"
}
```

Advisory Cache Table:
```json
{
  "PK": "ADVISORY#<disease_id>",
  "SK": "LOCATION#<location_hash>",
  "TTL": "timestamp",
  "advisory": {
    "treatments": "array",
    "dosage": "string",
    "timing": "string",
    "precautions": "array"
  },
  "language": "string"
}
```

Community Data Table:
```json
{
  "PK": "COMMUNITY#<region_id>",
  "SK": "REPORT#<timestamp>",
  "GSI1PK": "PEST#<pest_type>",
  "GSI1SK": "DATE#<date>",
  "pestType": "string",
  "severity": "number",
  "location": {
    "latitude": "number",
    "longitude": "number"
  },
  "reporterId": "string",
  "verified": "boolean"
}
```

## Data Models

### Core Domain Models

#### Crop Disease Model
```typescript
interface CropDisease {
  id: string;
  name: string;
  scientificName: string;
  localNames: Record<string, string>; // language -> local name
  affectedCrops: string[];
  symptoms: Symptom[];
  treatments: Treatment[];
  severity: DiseaseSeverity;
  seasonality: Season[];
}

interface Symptom {
  description: string;
  visualIndicators: string[];
  stage: DiseaseStage;
}

interface Treatment {
  type: TreatmentType;
  activeIngredient: string;
  dosage: string;
  applicationMethod: string;
  timing: string;
  cost: number;
  effectiveness: number;
  safetyRating: SafetyRating;
}
```

#### Market Data Model
```typescript
interface Market {
  id: string;
  name: string;
  location: GeoLocation;
  type: MarketType;
  operatingHours: TimeRange[];
  supportedCrops: string[];
  facilities: MarketFacility[];
  contactInfo: ContactInfo;
}

interface PriceData {
  marketId: string;
  cropType: string;
  variety: string;
  price: number;
  unit: string;
  quantity: number;
  quality: QualityGrade;
  timestamp: Date;
  source: DataSource;
}
```

#### User Profile Model
```typescript
interface FarmerProfile {
  id: string;
  name: string;
  phoneNumber: string;
  location: GeoLocation;
  preferredLanguage: string;
  farmDetails: FarmDetails;
  preferences: UserPreferences;
  subscriptions: Subscription[];
}

interface FarmDetails {
  size: number; // in acres
  soilType: SoilType;
  irrigationType: IrrigationType;
  primaryCrops: string[];
  seasonalCrops: Record<Season, string[]>;
}
```

### Integration Models

#### ONDC Integration Model
```typescript
interface ONDCProduct {
  id: string;
  name: string;
  category: ProductCategory;
  activeIngredient: string;
  manufacturer: string;
  price: number;
  availability: boolean;
  sellerId: string;
  sellerLocation: GeoLocation;
  certifications: Certification[];
}

interface ONDCOrder {
  id: string;
  buyerId: string;
  sellerId: string;
  products: OrderItem[];
  totalAmount: number;
  deliveryAddress: Address;
  status: OrderStatus;
  paymentMethod: PaymentMethod;
  estimatedDelivery: Date;
}
```

#### Bhashini Integration Model
```typescript
interface VoiceRequest {
  audioData: ArrayBuffer;
  sourceLanguage: string;
  targetLanguage?: string;
  domain: string; // agriculture
  format: AudioFormat;
}

interface VoiceResponse {
  transcription: string;
  confidence: number;
  language: string;
  intent?: string;
  entities?: Record<string, any>;
}
```

Now I need to use the prework tool to analyze the acceptance criteria before writing the Correctness Properties section.
## Correctness Properties

*A property is a characteristic or behavior that should hold true across all valid executions of a system—essentially, a formal statement about what the system should do. Properties serve as the bridge between human-readable specifications and machine-verifiable correctness guarantees.*

Based on the requirements analysis, the following correctness properties ensure the system behaves correctly across all valid inputs and conditions:

### Performance Properties

**Property 1: Response Time Consistency**
*For any* disease detection request, advisory generation, or system startup on target devices, the response time should be within the specified limits (3 seconds for detection, 10 seconds for advisory, 5 seconds for startup)
**Validates: Requirements 1.1, 2.1, 8.1, 8.3**

**Property 2: Resource Efficiency**
*For any* normal usage pattern, the system should consume less than the specified resource limits (100MB storage, 10MB daily data, optimized battery usage)
**Validates: Requirements 8.2, 8.4, 8.5**

### Offline-First Properties

**Property 3: Offline Core Functionality**
*For any* core operation (disease detection, cached advisory retrieval) when network is unavailable, the system should provide results using local resources without degradation
**Validates: Requirements 1.2, 7.1**

**Property 4: Data Synchronization Consistency**
*For any* cached data, when connectivity is restored, synchronization should update local content while preserving user actions queued during offline periods
**Validates: Requirements 7.2, 7.6**

### Data Quality and Safety Properties

**Property 5: Safety Filter Completeness**
*For any* treatment recommendation generated by the system, no banned substances (according to Indian agricultural regulations) should appear in the output
**Validates: Requirements 2.3**

**Property 6: Data Validation Integrity**
*For any* external data source (government APIs, user reports, market data), validation should be applied to ensure consistency and accuracy before use
**Validates: Requirements 6.6, 11.4**

### Geospatial and Market Properties

**Property 7: Market Search Completeness**
*For any* price query with valid location and crop type, all markets within 50km radius should be included in the search results
**Validates: Requirements 3.1**

**Property 8: Net Profit Calculation Accuracy**
*For any* market option, the net profit calculation should correctly subtract transportation costs from gross revenue using current distance and fuel price data
**Validates: Requirements 3.2, 3.5**

**Property 9: Market Ranking Correctness**
*For any* set of market results, markets should be ranked by net profit (not just price) in descending order
**Validates: Requirements 3.4**

### Language and Voice Properties

**Property 10: Multilingual Consistency**
*For any* system response when Hindi is requested, the output should be provided in Hindi using Bhashini API for voice synthesis and include both local and scientific names for agricultural terms
**Validates: Requirements 2.4, 4.1, 4.3, 10.2, 10.3**

**Property 11: Voice Recognition Robustness**
*For any* voice input with confidence below 70% or in noisy farm environments, the system should either request clarification or gracefully handle the input without errors
**Validates: Requirements 4.4, 4.5**

### Integration and Supply Chain Properties

**Property 12: Treatment-to-Product Mapping**
*For any* treatment recommendation provided, the system should search ONDC network for available products and display options from multiple local suppliers when available
**Validates: Requirements 5.1, 5.3**

**Property 13: Product Alternative Suggestion**
*For any* unavailable product, the system should suggest alternatives with similar active ingredients from the approved agricultural inputs catalog
**Validates: Requirements 5.5, 5.7**

### Community Intelligence Properties

**Property 14: Outbreak Prediction Accuracy**
*For any* pest outbreak detection, alerts should be sent to farmers within 5km radius while protecting reporter privacy through data anonymization
**Validates: Requirements 6.2, 6.3, 6.5**

### Caching and Storage Properties

**Property 15: Intelligent Caching Strategy**
*For any* caching operation, the system should prioritize content based on user's crop types and location, maintaining the 50 most recent advisories while adapting to storage constraints
**Validates: Requirements 7.3, 7.4, 10.7**

### Security and Privacy Properties

**Property 16: Data Transmission Security**
*For any* data transmission, TLS 1.3 encryption should be used and sensitive data should be encrypted at rest using AES-256
**Validates: Requirements 9.1, 9.2**

**Property 17: Privacy Protection Compliance**
*For any* data collection or sharing operation, explicit user consent should be obtained for location data, and personal information should be anonymized before sharing with external parties
**Validates: Requirements 9.3, 9.4**

**Property 18: User Privacy Control**
*For any* user request, data deletion options and privacy controls should be available and functional
**Validates: Requirements 9.7**

### System Resilience Properties

**Property 19: Graceful Degradation**
*For any* resource constraint (low memory, poor connectivity, API unavailability), the system should gracefully reduce functionality or use cached alternatives with appropriate user notifications
**Validates: Requirements 8.6, 11.6**

**Property 20: Scalability and Availability**
*For any* load condition up to 100,000 concurrent users, the system should maintain 99.9% uptime and automatically provision resources as needed
**Validates: Requirements 12.2, 12.3, 12.4**

## Error Handling

### Network Connectivity Errors
- **Offline Mode Activation**: When network is unavailable, the system automatically switches to offline mode with clear UI indicators
- **Request Queuing**: Failed requests due to connectivity issues are queued and retried when connection is restored
- **Graceful Degradation**: Features requiring internet connectivity display appropriate messages and offer offline alternatives

### API Integration Errors
- **Circuit Breaker Pattern**: Implement circuit breakers for external API calls (e-NAM, Agmarknet, ONDC) to prevent cascade failures
- **Retry Logic**: Exponential backoff retry strategy for transient API failures
- **Fallback Data**: Use cached data when external APIs are unavailable, with clear staleness indicators

### Device Resource Errors
- **Memory Management**: Automatic cleanup of background processes when device memory is low
- **Storage Management**: Intelligent cache eviction based on usage patterns and available storage
- **Battery Optimization**: Reduce background processing and network requests when battery is low

### Data Quality Errors
- **Input Validation**: Comprehensive validation for user inputs, image quality, and voice commands
- **Data Sanitization**: Clean and validate all external data sources before processing
- **Confidence Thresholds**: Reject or flag results below confidence thresholds with user guidance

### Security Error Handling
- **Authentication Failures**: Secure handling of OTP verification failures with rate limiting
- **Encryption Errors**: Fail securely when encryption/decryption operations fail
- **Privacy Violations**: Automatic blocking of operations that would violate user privacy settings

## Testing Strategy

### Dual Testing Approach

The testing strategy employs both unit testing and property-based testing to ensure comprehensive coverage:

**Unit Tests** focus on:
- Specific examples and edge cases for each component
- Integration points between mobile app and cloud services
- Error conditions and boundary cases
- Device-specific compatibility testing

**Property-Based Tests** focus on:
- Universal properties that hold across all valid inputs
- Comprehensive input coverage through randomization
- Performance characteristics under various conditions
- Security and privacy guarantees

### Property-Based Testing Configuration

- **Testing Framework**: Use fast-check for JavaScript/TypeScript components and Hypothesis for Python Lambda functions
- **Test Iterations**: Minimum 100 iterations per property test to ensure statistical confidence
- **Test Tagging**: Each property test tagged with format: **Feature: kisan-mitra, Property {number}: {property_text}**
- **Data Generation**: Custom generators for agricultural data (crop types, diseases, locations, weather conditions)

### Testing Infrastructure

**Mobile Testing**:
- Device farm testing on various Android devices (2GB RAM minimum)
- Network condition simulation (2G/3G/offline scenarios)
- TensorFlow Lite model performance testing across device configurations

**Cloud Testing**:
- AWS Lambda cold start and warm execution testing
- DynamoDB query performance testing with geospatial data
- API integration testing with mock external services

**End-to-End Testing**:
- Complete user journey testing from disease detection to product purchase
- Multi-language testing with Bhashini API integration
- Offline-to-online transition testing

### Performance Testing

**Load Testing**:
- Simulate up to 100,000 concurrent users during peak agricultural seasons
- Test auto-scaling behavior under varying load conditions
- Measure response times under different network conditions

**Resource Testing**:
- Memory usage profiling on low-end Android devices
- Battery consumption measurement during typical usage patterns
- Storage efficiency testing with various cache sizes

### Security Testing

**Penetration Testing**:
- API security testing for all AWS Lambda endpoints
- Mobile app security testing for data storage and transmission
- ONDC integration security validation

**Privacy Testing**:
- Data anonymization verification
- User consent flow testing
- Data deletion and privacy control validation

The testing strategy ensures that Kisan-Mitra meets all functional requirements while maintaining high performance, security, and reliability standards across diverse usage scenarios and device configurations.