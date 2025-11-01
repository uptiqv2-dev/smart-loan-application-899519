# Loan Application Micro App - Technical Implementation Plan

## Tech Stack

- React 19 + TypeScript
- Vite build tool
- Tailwind CSS v4
- shadcn/ui components
- React Hook Form + Zod validation
- React Router v7
- Axios + TanStack Query
- Zustand (state management)

## Page-by-Page Implementation Plan

### 1. Landing/Welcome Page (`/`)

**Components:**

- `LandingPage` - Main container
- `WelcomeHero` - Introduction section
- `ProductPreview` - Brief overview of loan products
- `StartApplicationButton` - CTA to begin

**Utils:**

- `analytics.ts` - Track user interactions
- `storage.ts` - Session persistence

**API:**

- GET `/api/loan-products/preview` - Basic product info

### 2. Initial Assessment Page (`/assessment`)

**Components:**

- `AssessmentPage` - Main container
- `QuestionWidget` - Dynamic question renderer
- `ProgressIndicator` - Progress tracking
- `NavigationControls` - Back/Next buttons

**Features:**

- `QuestionEngine` - Dynamic question logic
- `AnswerValidator` - Real-time validation
- `ConditionalRenderer` - Show/hide based on answers

**Types:**

- `Question`, `Answer`, `QuestionType`, `ValidationRule`

**Utils:**

- `questionLogic.ts` - Conditional question logic
- `assessmentValidator.ts` - Answer validation

**API:**

- GET `/api/questions/initial` - First set of questions
- POST `/api/assessment/answers` - Submit answers
- GET `/api/questions/next` - Get next questions based on answers

### 3. AI Recommendation Page (`/recommendations`)

**Components:**

- `RecommendationPage` - Main container
- `AIRecommendationCard` - Individual product card
- `ComparisonTable` - Side-by-side comparison
- `ProductSelector` - Selection interface
- `LoadingSpinner` - AI processing indicator

**Features:**

- `RecommendationEngine` - Process AI suggestions
- `ProductComparer` - Compare features
- `SelectionManager` - Handle product selection

**Types:**

- `LoanProduct`, `Recommendation`, `ProductFeature`, `Comparison`

**Utils:**

- `productCalculator.ts` - Calculate loan terms
- `recommendationParser.ts` - Parse AI responses

**API:**

- POST `/api/ai/recommendations` - Get AI recommendations
- GET `/api/products/{id}/details` - Detailed product info

### 4. Product Details Page (`/product/:id`)

**Components:**

- `ProductDetailsPage` - Main container
- `ProductOverview` - Key features display
- `TermsCalculator` - Interactive loan calculator
- `EligibilityChecker` - Requirements display
- `ConfirmSelectionButton` - Proceed to application

**Features:**

- `LoanCalculator` - Real-time calculations
- `EligibilityValidator` - Check user eligibility

**Utils:**

- `loanCalculations.ts` - Interest, EMI calculations
- `eligibilityRules.ts` - Product eligibility logic

**API:**

- GET `/api/products/{id}/full` - Complete product details
- POST `/api/eligibility/check` - Verify eligibility

### 5. Dynamic Application Form (`/application`)

**Components:**

- `ApplicationFormPage` - Main container
- `DynamicFormSection` - Renders form sections
- `FormFieldRenderer` - Individual field renderer
- `FormProgress` - Multi-step progress
- `ValidationSummary` - Error display

**Features:**

- `FormEngine` - Dynamic form generation
- `FieldValidator` - Real-time field validation
- `SectionManager` - Multi-step form logic

**Types:**

- `FormField`, `FormSection`, `FieldType`, `ValidationError`

**Utils:**

- `formBuilder.ts` - Build dynamic forms
- `fieldValidators.ts` - Field-specific validation

**API:**

- GET `/api/forms/{productId}` - Get form schema
- POST `/api/application/save` - Auto-save progress
- POST `/api/application/validate` - Validate sections

### 6. Document Upload Page (`/documents`)

**Components:**

- `DocumentUploadPage` - Main container
- `RequiredDocsList` - Dynamic requirements list
- `FileUploader` - Drag & drop upload
- `DocumentPreview` - View uploaded files
- `UploadProgress` - Progress indicator

**Features:**

- `DocumentManager` - File upload/management
- `RequirementEngine` - Dynamic doc requirements
- `FileValidator` - Validate file types/sizes

**Types:**

- `DocumentType`, `UploadStatus`, `FileValidation`

**Utils:**

- `fileUploader.ts` - Handle file uploads
- `documentRequirements.ts` - Dynamic requirements
- `fileValidator.ts` - File validation logic

**API:**

- GET `/api/documents/requirements/{productId}` - Required documents
- POST `/api/documents/upload` - Upload files
- DELETE `/api/documents/{id}` - Remove files

### 7. Review & Submit Page (`/review`)

**Components:**

- `ReviewPage` - Main container
- `ApplicationSummary` - Form data summary
- `DocumentsList` - Uploaded documents
- `TermsAgreement` - T&C acceptance
- `SubmitButton` - Final submission

**Features:**

- `DataAggregator` - Compile all application data
- `SubmissionValidator` - Final validation

**Utils:**

- `applicationSerializer.ts` - Format data for submission
- `submissionValidator.ts` - Pre-submit validation

**API:**

- POST `/api/application/submit` - Final submission
- GET `/api/application/summary` - Pre-submit summary

### 8. Confirmation Page (`/confirmation`)

**Components:**

- `ConfirmationPage` - Main container
- `SubmissionSuccess` - Success message
- `ApplicationDetails` - Reference number, next steps
- `ContactInfo` - Support information

**API:**

- GET `/api/application/{id}/status` - Application status

## Common Components & Features

### Layout Components

- `AppLayout` - Main app wrapper
- `Header` - Navigation header
- `Footer` - App footer
- `Sidebar` - Navigation sidebar (if needed)

### Shared Components

- `LoadingSpinner` - Loading states
- `ErrorBoundary` - Error handling
- `Toast` - Notifications
- `Modal` - Popup dialogs
- `StepIndicator` - Progress tracking

### State Management (Zustand)

- `useApplicationStore` - Application data
- `useUIStore` - UI state (modals, loading)
- `useUserStore` - User information

### Utilities

- `api.ts` - API client configuration
- `constants.ts` - App constants
- `validators.ts` - Common validation functions
- `formatters.ts` - Data formatting utilities
- `storage.ts` - Local storage management

### Types

- `Application` - Complete application data
- `User` - User information
- `ApiResponse` - API response types
- `FormData` - Form-related types

### Services

- `applicationService.ts` - Application CRUD operations
- `documentService.ts` - Document management
- `aiService.ts` - AI recommendation calls
- `validationService.ts` - Validation logic

## API Endpoints Required

### Core Endpoints

- `GET /api/questions/initial` - Initial questionnaire
- `POST /api/assessment/answers` - Submit assessment answers
- `GET /api/questions/next` - Conditional next questions
- `POST /api/ai/recommendations` - AI product recommendations
- `GET /api/products/{id}` - Product details
- `POST /api/eligibility/check` - Eligibility validation
- `GET /api/forms/{productId}` - Dynamic form schema
- `POST /api/application/save` - Auto-save application
- `GET /api/documents/requirements/{productId}` - Document requirements
- `POST /api/documents/upload` - Upload documents
- `POST /api/application/submit` - Final submission
- `GET /api/application/{id}/status` - Application status

## Implementation Phases

### Phase 1: Core Setup & Landing

- Project setup with routing
- Landing page
- Basic layout components

### Phase 2: Assessment Engine

- Dynamic questionnaire system
- Question widget with validation
- Assessment page

### Phase 3: AI Recommendations

- AI integration
- Product recommendation display
- Product selection logic

### Phase 4: Application Forms

- Dynamic form generation
- Multi-step form with validation
- Auto-save functionality

### Phase 5: Document Management

- Dynamic document requirements
- File upload system
- Document validation

### Phase 6: Review & Submission

- Application review page
- Final submission flow
- Confirmation page

### Phase 7: Polish & Testing

- Error handling
- Loading states
- Mobile responsiveness
- Form persistence
