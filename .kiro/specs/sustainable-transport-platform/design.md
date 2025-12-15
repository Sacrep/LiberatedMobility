# Design Document

## Overview

Liberated Mobility is a microservices-based web application that provides integrated car-free transportation solutions. The system consists of a React frontend, Spring Boot backend services, and MongoDB/Redis storage layer, all containerized and orchestrated with Kubernetes. The platform integrates with external APIs to provide real-time public transit information, optimized cycling routes, and car-sharing cost analysis.

## Architecture

The system follows a layered architecture pattern with clear separation of concerns through service layers, designed for containerized deployment:

```
┌─────────────────┐    ┌──────────────────┐    ┌─────────────────┐
│   React SPA     │    │   Spring Boot    │    │  External APIs  │
│   (Frontend)    │◄──►│   Application    │◄──►│  (Transit/Maps) │
│  (Docker)       │    │   (Docker)       │    └─────────────────┘
└─────────────────┘    └──────────────────┘           
                                │
                    ┌───────────┼───────────┐
                    │           │           │
            ┌───────▼──┐ ┌──────▼──┐ ┌──────▼──────┐
            │Train     │ │Cycling  │ │Car-sharing  │
            │Service   │ │Service  │ │Service      │
            │Layer     │ │Layer    │ │Layer        │
            └───────┬──┘ └──────┬──┘ └──────┬──────┘
                    │           │           │
                ┌───▼───────────▼───────────▼───┐
                │     Data Layer (MongoDB)      │
                │     Cache Layer (Redis)       │
                │        (Docker)               │
                └───────────────────────────────┘
```

**Deployment Architecture:**
- All components containerized with Docker for consistent deployment
- Kubernetes orchestration for scaling and high availability
- Health check endpoints for monitoring and container management
- Rolling update support for zero-downtime deployments
- Vite build optimization for faster development and production builds

## Components and Interfaces

### Frontend Components

**React Application Structure (Vite-based):**
- `App.tsx` - Main application component with routing
- `components/transit/` - Public transit planning interface
- `components/cycling/` - Bike route and health tracking interface  
- `components/carsharing/` - Cost comparison interface
- `components/shared/` - Common UI components (maps, forms, navigation)
- `services/api.ts` - API client for backend communication
- `hooks/` - Custom React hooks for state management
- `vite.config.ts` - Vite build configuration with optimizations

**Responsive Design Strategy:**
- Mobile-first approach with touch-optimized interfaces
- Desktop layouts utilizing larger screen space for enhanced map visualization
- Progressive Web App capabilities for offline functionality
- Adaptive component sizing based on viewport dimensions
- Vite-powered development server with hot module replacement (HMR)
- Optimized production builds with code splitting and tree shaking

**Key Frontend Interfaces:**
```typescript
interface Route {
  id: string;
  origin: Location;
  destination: Location;
  mode: 'transit' | 'cycling' | 'carsharing';
  duration: number;
  distance?: number;
  cost?: number;
  instructions?: JourneyInstruction[];
}

interface Location {
  latitude: number;
  longitude: number;
  address: string;
}

interface CyclingRoute extends Route {
  elevation: number;
  difficulty: 'easy' | 'moderate' | 'hard';
  weatherSuitability: boolean;
  elevationProfile: ElevationPoint[];
}

interface JourneyInstruction {
  step: number;
  description: string;
  connection?: ConnectionInfo;
}

interface CostComparison {
  carSharing: MonthlyExpense;
  ownership: OwnershipExpense;
  spaceSavings: SpaceSavings;
}

interface OwnershipExpense {
  insurance: number;
  maintenance: number;
  parking: number;
  fuel: number;
  total: number;
}
```

### Backend Application

**Spring Boot Application Structure:**
- `@RestController` classes for API endpoints
- `@Service` layer for business logic separation
- `@Repository` layer for data access
- Configuration classes for external API integration

**Service Layer Components:**

**TrainService:**
- Integrates with international train APIs for route planning and schedules
- Calculates train journey options with connections and travel times
- Provides step-by-step journey instructions including connections
- Identifies cheapest ticket sources and external booking links
- Caches route and schedule data for offline access

**CyclingService:**
- Integrates with mapping APIs for bike-friendly routes with bicycle infrastructure data
- Provides weather-based route recommendations for safety
- Calculates route information (distance, duration, elevation profile)
- Prioritizes bike lanes and minimizes dangerous traffic areas

**CarSharingService:**
- Calculates comprehensive cost comparisons with car ownership using hardcoded provider data
- Includes all ownership expenses: insurance, maintenance, parking, and fuel
- Analyzes parking space requirements and associated costs
- Provides real-time financial projection updates
- Compares pricing across multiple hardcoded car-sharing providers

**Common Infrastructure:**
- Rate limiting and caching coordination for API compliance
- Circuit breaker pattern for external API calls with graceful degradation
- Unified error handling and logging with correlation IDs
- Health check endpoints for Kubernetes monitoring
- Responsive design components for mobile and desktop optimization
- Accessibility support for screen readers and keyboard navigation

### External API Integrations

**Train APIs:**
- International train schedule and route data with real-time updates
- Ticket price comparison and booking link aggregation
- Connection information and service details
- Rate-limited with caching and request throttling

**Mapping APIs:**
- OpenStreetMap with comprehensive bicycle infrastructure data
- Elevation and terrain information for route optimization
- Weather service integration for cycling safety recommendations
- Bike lane prioritization and traffic area avoidance

**Resilience Patterns:**
- Circuit breaker implementation for API failures
- Graceful degradation with cached data when APIs are unavailable
- User notification system for service limitations
- Exponential backoff retry logic for transient failures

## Data Models

### Core Entities

**Route Search Document:**
```json
{
  "_id": "ObjectId",
  "searchQuery": {
    "origin": "Location",
    "destination": "Location",
    "mode": "train|cycling|carsharing",
    "preferences": "object"
  },
  "results": ["Route"],
  "searchedAt": "Date"
}
```

**Route Cache Document:**
```json
{
  "_id": "ObjectId",
  "routeKey": "string", // hash of origin+destination+mode
  "routeData": "Route",
  "externalApiData": "object",
  "cachedAt": "Date",
  "expiresAt": "Date"
}
```

### Database Schema Design

**MongoDB Collections:**
- `route_searches` - Search queries and results for analytics
- `route_cache` - Cached route calculations for offline access
- `cost_analysis` - Saved cost comparison scenarios with real-time updates
- `carsharing_providers` - Hardcoded car-sharing provider pricing and service data
- `train_schedules` - Cached international train schedule data
- `cycling_routes` - Optimized bike routes with elevation profiles

**Redis Cache Structure:**
- `routes:{hash}` - Temporary route calculations (TTL: 1 hour)
- `trains:{route_id}` - Train schedule data for offline access (TTL: 4 hours)
- `weather:{location}` - Weather data for cycling recommendations (TTL: 30 minutes)
- `cost_projections:{pattern_hash}` - Real-time cost calculation cache (TTL: 2 hours)
- `provider_pricing:{location}` - Multi-provider pricing data (TTL: 6 hours)

## Correctness Properties

*A property is a characteristic or behavior that should hold true across all valid executions of a system-essentially, a formal statement about what the system should do. Properties serve as the bridge between human-readable specifications and machine-verifiable correctness guarantees.*

**Property 1: Train route calculation completeness**
*For any* valid origin and destination location pair, the train route calculation service should return at least one journey option with travel time and connection information
**Validates: Requirements 1.1**

**Property 2: Train route display information completeness**
*For any* calculated train route, the display should include departure schedules and basic service information
**Validates: Requirements 1.2**

**Property 3: Journey instruction generation**
*For any* selected train route, the system should generate a non-empty list of step-by-step journey instructions including connections
**Validates: Requirements 1.3**

**Property 4: Ticket source recommendation availability**
*For any* train route display, the system should provide external links to sources where tickets can be purchased, prioritizing the cheapest options
**Validates: Requirements 1.4**

**Property 5: Cycling route optimization**
*For any* cycling route request, the calculated path should prioritize bike lanes, minimize dangerous traffic areas, and consider elevation changes
**Validates: Requirements 2.1**

**Property 6: Cycling route information completeness**
*For any* cycling route display, the information should include estimated travel time, distance, and elevation profile data
**Validates: Requirements 2.2**

**Property 7: Weather-based route adaptation**
*For any* cycling route request with adverse weather conditions, the system should modify route recommendations to account for weather safety
**Validates: Requirements 2.3**

**Property 8: Cost calculation accuracy**
*For any* transportation usage pattern, the cost analyzer should produce realistic monthly expense calculations using predefined provider pricing
**Validates: Requirements 3.1**

**Property 9: Cost comparison completeness**
*For any* cost comparison display, all ownership expenses (insurance, maintenance, parking, fuel) should be included in the calculation
**Validates: Requirements 3.2**

**Property 10: Space savings calculation**
*For any* car ownership scenario, the parking space analysis should calculate space requirements and associated costs accurately
**Validates: Requirements 3.3**

**Property 11: Real-time cost updates**
*For any* modification to usage patterns, the financial projections should update immediately and reflect the changes accurately
**Validates: Requirements 3.4**

**Property 12: Multi-provider pricing comparison**
*For any* location with multiple car-sharing services, the system should compare pricing across all hardcoded providers
**Validates: Requirements 3.5**

**Property 13: Offline data availability**
*For any* essential route and schedule data, when network connectivity is limited, the cached data should remain accessible to users
**Validates: Requirements 4.3**

**Property 14: Accessibility compliance**
*For any* user interface element, screen reader compatibility and keyboard navigation should be maintained according to accessibility standards
**Validates: Requirements 4.5**

**Property 15: Health endpoint responsiveness**
*For any* health check request, the monitoring endpoints should return appropriate status codes and response data within acceptable time limits
**Validates: Requirements 5.5**

**Property 16: Train API integration reliability**
*For any* train journey data request, the system should successfully integrate with international train APIs and handle response data correctly
**Validates: Requirements 6.1**

**Property 17: Mapping API integration for cycling**
*For any* cycling route calculation, the system should utilize mapping services that include bicycle infrastructure data in route planning
**Validates: Requirements 6.2**

**Property 18: Graceful API failure handling**
*For any* external API failure, the system should continue operating with reduced functionality and inform users of current limitations
**Validates: Requirements 6.4**

**Property 19: Rate limiting and caching compliance**
*For any* external API with rate limits, the system should implement appropriate caching and request throttling to maintain service availability
**Validates: Requirements 6.5**

## Error Handling

### API Integration Error Handling
- **Circuit Breaker Pattern**: Implement circuit breakers for external API calls with configurable failure thresholds
- **Graceful Degradation**: When external APIs fail, provide cached data or reduced functionality rather than complete failure
- **Retry Logic**: Implement exponential backoff for transient API failures
- **Timeout Management**: Set appropriate timeouts for all external API calls to prevent hanging requests

### Data Validation and Processing
- **Input Validation**: Validate all user inputs for location data, route preferences, and cost analysis parameters
- **Data Sanitization**: Sanitize all external API responses before processing and storage
- **Boundary Checking**: Validate geographic coordinates, time ranges, and cost calculations for realistic values
- **Error Logging**: Comprehensive logging of all errors with correlation IDs for debugging

### User Experience Error Handling
- **Progressive Loading**: Show loading states and partial results while data is being fetched
- **Fallback Content**: Display cached or default content when real-time data is unavailable
- **User Notifications**: Clear, actionable error messages that guide users toward resolution
- **Offline Support**: Graceful handling of network connectivity issues with offline functionality

## Testing Strategy

### Unit Testing Approach
The system will use **JUnit 5** for Java backend testing and **Vitest** with **React Testing Library** for frontend testing. Unit tests will focus on:

- Individual service method validation
- Data transformation and calculation logic
- API response parsing and error handling
- Component rendering and user interaction

### Property-Based Testing Approach
The system will use **jqwik** for Java property-based testing and **fast-check** with **Vitest** for TypeScript/JavaScript property testing. Property-based tests will:

- Run a minimum of 100 iterations per property to ensure statistical confidence
- Generate random but realistic test data (locations, routes, user patterns)
- Verify universal properties hold across all valid inputs
- Test edge cases and boundary conditions automatically

Each property-based test will be tagged with comments explicitly referencing the correctness property from this design document using the format: **Feature: sustainable-transport-platform, Property {number}: {property_text}**

### Integration Testing
- **API Integration Tests**: Verify external API integrations with mock services
- **Database Integration Tests**: Test MongoDB and Redis operations with test containers
- **End-to-End Tests**: Automated browser testing of critical user workflows using Playwright
- **Build Integration Tests**: Verify Vite build process and bundle optimization

### Performance Testing
- **Load Testing**: Verify system performance under expected user loads
- **API Response Time Testing**: Ensure external API integrations meet performance requirements
- **Cache Effectiveness Testing**: Validate caching strategies reduce external API calls

### Containerization and Deployment Testing
- **Container Health Checks**: Verify health check endpoints respond correctly for Kubernetes monitoring
- **Rolling Update Testing**: Ensure zero-downtime deployments work correctly
- **Resource Isolation Testing**: Validate proper resource allocation in containerized environments
- **Scaling Testing**: Verify horizontal scaling capabilities under load

The testing strategy emphasizes both unit tests for specific examples and property-based tests for universal correctness, providing comprehensive coverage that catches both concrete bugs and general correctness violations. The containerized architecture enables consistent testing environments and reliable deployment processes.