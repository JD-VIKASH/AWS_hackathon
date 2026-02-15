# Design Document: Voice-First Multilingual Civic AI Assistant

## 1. Overview

### 1.1 System Purpose
The Voice-First Multilingual Civic AI Assistant is a full-stack web application that combines modern frontend technologies with advanced AI/ML capabilities to provide accessible civic assistance. The system architecture follows a clear separation between the presentation layer (React frontend), the intelligence layer (NLP and ML models), and the orchestration layer (FastAPI backend).

### 1.2 Design Principles
- **Accessibility First**: Voice-first interaction with visual feedback and fallback options
- **Multilingual by Default**: Seamless switching between English, Tamil, and Hindi
- **Explainability**: Clear reasoning for all recommendations with confidence scores
- **Safety**: Guardrails against hallucinations and clear boundaries on advice
- **Scalability**: Stateless design enabling horizontal scaling
- **Security**: Input validation, encryption, and privacy-preserving practices
- **Performance**: Optimized for low-bandwidth environments and mobile devices

### 1.3 Technology Stack Summary

**Frontend:**
- React 19 with Vite for fast development and optimized builds
- TypeScript for type safety and better developer experience
- Web Speech API for STT/TTS capabilities
- CSS Variables for theming and high contrast modes
- Axios for HTTP requests with interceptors

**Backend:**
- FastAPI (Python 3.10+) for high-performance async API
- Uvicorn ASGI server for production deployment
- Pydantic for request/response validation and serialization
- PyTorch for model inference
- Transformers library for Donut model integration

**AI/ML:**
- Donut (naver-clova-ix/donut-base-finetuned-docvqa) for document understanding
- Keyword/regex-based intent classification (v1)
- Fuzzy string matching for probabilistic eligibility
- Future: BERT/RoBERTa for advanced NLP

**Infrastructure:**
- AWS EC2 (g4dn.xlarge) for GPU inference workloads
- AWS Lambda for serverless CPU inference
- AWS S3 for temporary document storage
- AWS CloudFront for CDN and static asset delivery
- AWS Application Load Balancer for traffic distribution
- AWS Secrets Manager for secure configuration management

---

## 2. System Architecture

### 2.1 High-Level Architecture Diagram

```
┌─────────────────────────────────────────────────────────────────┐
│                         CLIENT LAYER                             │
│  ┌──────────────────┐         ┌──────────────────┐             │
│  │  React Frontend  │◄────────┤ Web Speech API   │             │
│  │  (Vite + TS)     │         │  (STT/TTS)       │             │
│  └────────┬─────────┘         └──────────────────┘             │
└───────────┼──────────────────────────────────────────────────────┘
            │
            │ HTTPS
            ▼
┌─────────────────────────────────────────────────────────────────┐
│                    CDN & LOAD BALANCING                          │
│  ┌──────────────────┐         ┌──────────────────┐             │
│  │  CloudFront CDN  │         │  Application     │             │
│  │  (Static Assets) │         │  Load Balancer   │             │
│  └──────────────────┘         └────────┬─────────┘             │
└─────────────────────────────────────────┼───────────────────────┘
                                          │
                                          ▼
┌─────────────────────────────────────────────────────────────────┐
│                      BACKEND SERVICES                            │
│  ┌──────────────────────────────────────────────────────────┐  │
│  │              FastAPI Backend (Python 3.10+)              │  │
│  │  ┌────────────┐  ┌────────────┐  ┌──────────────────┐  │  │
│  │  │ NLP Engine │  │ Eligibility│  │ Document Analyzer│  │  │
│  │  │ (Intent &  │  │ Engine     │  │ (Donut Model)    │  │  │
│  │  │  Entity)   │  │ (Rules +   │  │                  │  │  │
│  │  │            │  │  Fuzzy)    │  │                  │  │  │
│  │  └─────┬──────┘  └─────┬──────┘  └────────┬─────────┘  │  │
│  └────────┼───────────────┼──────────────────┼────────────┘  │
└───────────┼───────────────┼──────────────────┼───────────────┘
            │               │                  │
            ▼               ▼                  ▼
┌─────────────────────────────────────────────────────────────────┐
│                    DATA & STORAGE LAYER                          │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────────┐     │
│  │   Scheme     │  │  S3 Temp     │  │  AWS Secrets     │     │
│  │   Database   │  │  Storage     │  │  Manager         │     │
│  └──────────────┘  └──────────────┘  └──────────────────┘     │
└─────────────────────────────────────────────────────────────────┘
            ▲               ▲
            │               │
┌───────────┴───────────────┴─────────────────────────────────────┐
│                  COMPUTE INFRASTRUCTURE                          │
│  ┌──────────────────┐         ┌──────────────────┐             │
│  │  EC2 GPU         │         │  Lambda          │             │
│  │  (g4dn.xlarge)   │         │  (CPU Inference) │             │
│  └──────────────────┘         └──────────────────┘             │
└─────────────────────────────────────────────────────────────────┘
```

### 2.2 Component Interaction Flows

#### 2.2.1 Text/Voice Query Flow

1. **User Input**: User speaks or types query in React Frontend
2. **Voice Processing**: Web Speech API converts speech to text (if voice input)
3. **API Request**: Frontend sends query to `/chat` endpoint via HTTPS
4. **Language Detection**: NLP Engine detects language (English/Tamil/Hindi)
5. **Intent Classification**: NLP Engine classifies intent (eligibility_check, scheme_info, etc.)
6. **Entity Extraction**: NLP Engine extracts entities (age, income, location, community)
7. **Routing**: Based on intent, request routes to appropriate handler:
   - Eligibility check → Eligibility Engine
   - Scheme information → Scheme Database query
   - General question → NLP response generation
8. **Processing**: Handler processes request and generates response
9. **Response Formatting**: Response formatted with explanations and confidence scores
10. **API Response**: JSON response returned to Frontend
11. **Display**: Frontend displays text response
12. **TTS**: Frontend uses Web Speech API to speak response aloud

#### 2.2.2 Document Upload Flow

1. **File Selection**: User selects image/PDF file in Frontend
2. **Client Validation**: Frontend validates file type and size (<10MB)
3. **Upload Request**: Frontend sends multipart/form-data to `/analyze-document`
4. **Server Validation**: Backend validates file using magic number checking
5. **Temporary Storage**: File stored in S3 with unique ID and expiration
6. **Preprocessing**: Document Analyzer resizes image to 1024px max, converts to RGB
7. **Model Loading**: Donut model loaded on GPU (EC2) or CPU (Lambda)
8. **Image Encoding**: Donut encoder processes image into embeddings
9. **Question Answering**: Donut decoder answers predefined questions about document
10. **Information Extraction**: System extracts dates, amounts, parties, obligations
11. **Simplification**: Legal text converted to plain language
12. **Cleanup**: Temporary file deleted from S3
13. **Response**: JSON response with extracted info and summary returned
14. **Display**: Frontend renders document analysis results

#### 2.2.3 Eligibility Evaluation Flow

1. **User Profile**: System collects user profile from conversation context
2. **Scheme Retrieval**: All relevant schemes fetched from database
3. **Deterministic Rules**: Hard rules applied (age, income thresholds)
4. **Fuzzy Matching**: Probabilistic matching for occupation, location
5. **Scoring**: Confidence score calculated for each scheme
6. **Ranking**: Schemes ranked by confidence score
7. **Explanation Generation**: "Why?" explanations generated for top matches
8. **Disclaimer Addition**: Guidance disclaimer added to response
9. **Response**: Top 5 schemes returned with explanations

---

## 3. Frontend Architecture

### 3.1 Component Structure

```
src/
├── components/
│   ├── VoiceInterface/
│   │   ├── VoiceInterface.tsx
│   │   ├── VoiceVisualizer.tsx
│   │   ├── VoiceControls.tsx
│   │   └── useVoiceRecognition.ts
│   ├── ChatInterface/
│   │   ├── ChatInterface.tsx
│   │   ├── MessageList.tsx
│   │   ├── MessageBubble.tsx
│   │   ├── InputArea.tsx
│   │   └── TypingIndicator.tsx
│   ├── DocumentUpload/
│   │   ├── DocumentUpload.tsx
│   │   ├── FileDropzone.tsx
│   │   ├── UploadProgress.tsx
│   │   └── DocumentResults.tsx
│   ├── LanguageSelector/
│   │   ├── LanguageSelector.tsx
│   │   └── LanguageContext.tsx
│   ├── EligibilityResults/
│   │   ├── SchemeCard.tsx
│   │   ├── ExplanationPanel.tsx
│   │   └── ConfidenceIndicator.tsx
│   └── Accessibility/
│       ├── SkipLinks.tsx
│       ├── FocusTrap.tsx
│       └── HighContrastToggle.tsx
├── hooks/
│   ├── useVoice.ts
│   ├── useChat.ts
│   ├── useLanguage.ts
│   └── useAccessibility.ts
├── services/
│   ├── api.ts
│   ├── voiceService.ts
│   └── storageService.ts
├── types/
│   ├── chat.ts
│   ├── voice.ts
│   ├── document.ts
│   └── eligibility.ts
├── utils/
│   ├── languageDetection.ts
│   ├── validation.ts
│   └── formatting.ts
└── App.tsx
```


### 3.2 Key Frontend Components

#### 3.2.1 VoiceInterface Component

**Purpose**: Manage Web Speech API for STT and TTS, provide visual feedback

**Interface**:
```typescript
interface VoiceInterfaceProps {
  language: 'en' | 'ta' | 'hi';
  onTranscript: (text: string) => void;
  onError: (error: VoiceError) => void;
  wakeWordEnabled: boolean;
}

interface VoiceError {
  type: 'recognition' | 'synthesis' | 'not_supported';
  message: string;
}

class VoiceInterface {
  startListening(): void;
  stopListening(): void;
  speak(text: string, language: string): Promise<void>;
  isSupported(): boolean;
}
```

**Implementation Details**:
- Uses `SpeechRecognition` API for STT
- Uses `SpeechSynthesis` API for TTS
- Implements continuous listening with automatic restart
- Provides waveform visualization using Canvas API
- Handles browser compatibility (Chrome, Safari, Firefox)
- Implements error recovery for network issues

**State Management**:
```typescript
interface VoiceState {
  isListening: boolean;
  isSpeaking: boolean;
  transcript: string;
  interimTranscript: string;
  error: VoiceError | null;
  audioLevel: number;
}
```

#### 3.2.2 ChatInterface Component

**Purpose**: Display conversation history and handle user input

**Interface**:
```typescript
interface Message {
  id: string;
  role: 'user' | 'assistant';
  content: string;
  timestamp: Date;
  language: string;
}

interface ChatInterfaceProps {
  messages: Message[];
  onSendMessage: (content: string) => Promise<void>;
  isLoading: boolean;
}
```

**Features**:
- Auto-scroll to latest message
- Message grouping by timestamp
- Typing indicator animation
- Retry failed messages
- Copy message content
- Clear conversation history


#### 3.2.3 DocumentUpload Component

**Purpose**: Handle file selection, validation, upload, and results display

**Interface**:
```typescript
interface DocumentUploadProps {
  onUpload: (file: File) => Promise<DocumentAnalysisResult>;
  maxSizeBytes: number;
  acceptedTypes: string[];
}

interface DocumentAnalysisResult {
  documentType: string;
  extractedInfo: Record<string, any>;
  summary: string;
  confidence: number;
}
```

**Features**:
- Drag-and-drop file upload
- File type validation (JPEG, PNG, PDF)
- File size validation (<10MB)
- Upload progress bar
- Preview uploaded image
- Display extracted information in structured format
- Show confidence scores

#### 3.2.4 LanguageSelector Component

**Purpose**: Allow manual language selection and persist preference

**Interface**:
```typescript
interface LanguageSelectorProps {
  currentLanguage: 'en' | 'ta' | 'hi';
  onLanguageChange: (lang: 'en' | 'ta' | 'hi') => void;
}
```

**Features**:
- Dropdown or button group for language selection
- Display language names in native script
- Persist selection to localStorage
- Update all UI labels immediately
- Trigger re-render of conversation history

### 3.3 Custom Hooks

#### useVoiceRecognition Hook

```typescript
function useVoiceRecognition(language: string) {
  const [isListening, setIsListening] = useState(false);
  const [transcript, setTranscript] = useState('');
  const [error, setError] = useState<VoiceError | null>(null);

  const startListening = () => { /* ... */ };
  const stopListening = () => { /* ... */ };

  return { isListening, transcript, error, startListening, stopListening };
}
```

#### useChat Hook

```typescript
function useChat() {
  const [messages, setMessages] = useState<Message[]>([]);
  const [isLoading, setIsLoading] = useState(false);

  const sendMessage = async (content: string) => { /* ... */ };
  const clearHistory = () => { /* ... */ };

  return { messages, isLoading, sendMessage, clearHistory };
}
```


### 3.4 API Service Layer

```typescript
// src/services/api.ts
import axios from 'axios';

const API_BASE_URL = import.meta.env.VITE_API_BASE_URL;

const apiClient = axios.create({
  baseURL: API_BASE_URL,
  timeout: 30000,
  headers: {
    'Content-Type': 'application/json',
  },
});

// Request interceptor for adding auth tokens
apiClient.interceptors.request.use((config) => {
  const token = localStorage.getItem('auth_token');
  if (token) {
    config.headers.Authorization = `Bearer ${token}`;
  }
  return config;
});

// Response interceptor for error handling
apiClient.interceptors.response.use(
  (response) => response,
  (error) => {
    if (error.response?.status === 429) {
      // Rate limit exceeded
      throw new Error('Too many requests. Please try again later.');
    }
    throw error;
  }
);

export const chatAPI = {
  sendMessage: async (message: string, language: string, sessionId?: string) => {
    const response = await apiClient.post('/chat', {
      message,
      language,
      sessionId,
    });
    return response.data;
  },
};

export const eligibilityAPI = {
  checkEligibility: async (profile: UserProfile) => {
    const response = await apiClient.post('/eligibility', profile);
    return response.data;
  },
};

export const documentAPI = {
  analyzeDocument: async (file: File, language?: string) => {
    const formData = new FormData();
    formData.append('file', file);
    if (language) formData.append('language', language);

    const response = await apiClient.post('/analyze-document', formData, {
      headers: { 'Content-Type': 'multipart/form-data' },
      timeout: 60000, // 60 seconds for document processing
    });
    return response.data;
  },
};

export const healthAPI = {
  checkHealth: async () => {
    const response = await apiClient.get('/health');
    return response.data;
  },
};
```

---

## 4. Backend Architecture

### 4.1 Project Structure

```
backend/
├── app/
│   ├── main.py                 # FastAPI app entry point
│   ├── config.py               # Configuration management
│   ├── dependencies.py         # Dependency injection
│   ├── api/
│   │   ├── __init__.py
│   │   ├── chat.py             # Chat endpoint
│   │   ├── eligibility.py      # Eligibility endpoint
│   │   ├── document.py         # Document analysis endpoint
│   │   └── health.py           # Health check endpoint
│   ├── services/
│   │   ├── __init__.py
│   │   ├── nlp_engine.py       # NLP processing
│   │   ├── eligibility_engine.py  # Eligibility logic
│   │   ├── document_analyzer.py   # Donut model integration
│   │   └── scheme_service.py   # Scheme database queries
│   ├── models/
│   │   ├── __init__.py
│   │   ├── requests.py         # Pydantic request models
│   │   ├── responses.py        # Pydantic response models
│   │   ├── domain.py           # Domain models (Scheme, UserProfile)
│   │   └── context.py          # Conversation context
│   ├── utils/
│   │   ├── __init__.py
│   │   ├── validation.py       # Input validation
│   │   ├── security.py         # Security utilities
│   │   └── language.py         # Language utilities
│   └── data/
│       ├── schemes.json        # Scheme database (JSON for v1)
│       └── translations.json   # UI translations
├── tests/
│   ├── test_nlp.py
│   ├── test_eligibility.py
│   └── test_document.py
├── requirements.txt
├── Dockerfile
└── README.md
```


### 4.2 FastAPI Application Setup

```python
# app/main.py
from fastapi import FastAPI
from fastapi.middleware.cors import CORSMiddleware
from fastapi.middleware.gzip import GZipMiddleware
from app.api import chat, eligibility, document, health
from app.config import settings

app = FastAPI(
    title="Voice-First Multilingual Civic AI Assistant",
    description="API for civic assistance with voice and document processing",
    version="1.0.0",
)

# CORS configuration
app.add_middleware(
    CORSMiddleware,
    allow_origins=settings.ALLOWED_ORIGINS,
    allow_credentials=True,
    allow_methods=["GET", "POST"],
    allow_headers=["*"],
)

# Gzip compression for responses
app.add_middleware(GZipMiddleware, minimum_size=1000)

# Include routers
app.include_router(chat.router, prefix="/api", tags=["chat"])
app.include_router(eligibility.router, prefix="/api", tags=["eligibility"])
app.include_router(document.router, prefix="/api", tags=["document"])
app.include_router(health.router, prefix="/api", tags=["health"])

@app.on_event("startup")
async def startup_event():
    """Initialize services on startup"""
    # Load ML models
    # Initialize database connections
    # Load scheme data
    pass

@app.on_event("shutdown")
async def shutdown_event():
    """Cleanup on shutdown"""
    # Close database connections
    # Release ML model resources
    pass
```

### 4.3 Configuration Management

```python
# app/config.py
from pydantic_settings import BaseSettings
from typing import List

class Settings(BaseSettings):
    # API Settings
    API_V1_STR: str = "/api"
    PROJECT_NAME: str = "Voice Civic AI Assistant"
    
    # CORS
    ALLOWED_ORIGINS: List[str] = ["http://localhost:5173", "https://yourdomain.com"]
    
    # AWS Settings
    AWS_REGION: str = "us-east-1"
    S3_BUCKET_NAME: str = "civic-ai-documents"
    S3_DOCUMENT_EXPIRY_HOURS: int = 24
    
    # Model Settings
    DONUT_MODEL_NAME: str = "naver-clova-ix/donut-base-finetuned-docvqa"
    MODEL_DEVICE: str = "cuda"  # or "cpu"
    MODEL_CACHE_DIR: str = "./model_cache"
    
    # Security
    SECRET_KEY: str
    ACCESS_TOKEN_EXPIRE_HOURS: int = 24
    
    # Rate Limiting
    RATE_LIMIT_PER_MINUTE: int = 60
    
    # File Upload
    MAX_UPLOAD_SIZE_MB: int = 10
    ALLOWED_FILE_TYPES: List[str] = ["image/jpeg", "image/png", "application/pdf"]
    
    class Config:
        env_file = ".env"

settings = Settings()
```


### 4.4 API Endpoints

#### 4.4.1 POST /api/chat

**Purpose**: Handle conversational queries with intent classification and response generation

**Request Model**:
```python
from pydantic import BaseModel, Field
from typing import Optional, List, Dict

class ChatRequest(BaseModel):
    message: str = Field(..., min_length=1, max_length=1000)
    language: str = Field(..., pattern="^(en|ta|hi)$")
    session_id: Optional[str] = None
    context: Optional[Dict] = None
```

**Response Model**:
```python
class ChatResponse(BaseModel):
    response: str
    intent: str
    entities: Dict[str, any]
    session_id: str
    suggestions: Optional[List[str]] = None
    confidence: float = Field(ge=0.0, le=1.0)
```

**Implementation**:
```python
# app/api/chat.py
from fastapi import APIRouter, Depends, HTTPException
from app.models.requests import ChatRequest
from app.models.responses import ChatResponse
from app.services.nlp_engine import NLPEngine
from app.dependencies import get_nlp_engine

router = APIRouter()

@router.post("/chat", response_model=ChatResponse)
async def chat(
    request: ChatRequest,
    nlp_engine: NLPEngine = Depends(get_nlp_engine)
):
    try:
        # Detect language if not provided
        detected_lang = nlp_engine.detect_language(request.message)
        
        # Classify intent
        intent = nlp_engine.classify_intent(request.message, detected_lang)
        
        # Extract entities
        entities = nlp_engine.extract_entities(request.message, detected_lang)
        
        # Generate response based on intent
        response_text = nlp_engine.generate_response(
            intent, entities, request.context
        )
        
        # Generate suggestions
        suggestions = nlp_engine.generate_suggestions(intent, entities)
        
        return ChatResponse(
            response=response_text,
            intent=intent.value,
            entities=entities,
            session_id=request.session_id or generate_session_id(),
            suggestions=suggestions,
            confidence=0.85
        )
    except Exception as e:
        raise HTTPException(status_code=500, detail=str(e))
```


#### 4.4.2 POST /api/eligibility

**Purpose**: Evaluate user eligibility for government schemes

**Request Model**:
```python
class EligibilityRequest(BaseModel):
    age: Optional[int] = Field(None, ge=0, le=150)
    income: Optional[float] = Field(None, ge=0)
    location: Optional[str] = Field(None, max_length=100)
    community: Optional[str] = Field(None, max_length=50)
    occupation: Optional[str] = Field(None, max_length=100)
    gender: Optional[str] = Field(None, pattern="^(male|female|other)$")
    disability: Optional[bool] = None
    additional_info: Optional[Dict] = {}
```

**Response Model**:
```python
class SchemeMatch(BaseModel):
    scheme_id: str
    scheme_name: str
    confidence: float = Field(ge=0.0, le=1.0)
    explanation: str
    matched_criteria: List[str]
    benefits: str
    application_process: str
    estimated_benefit: Optional[str] = None
    disclaimer: str = "This is guidance only, not legal or financial advice."

class EligibilityResponse(BaseModel):
    matches: List[SchemeMatch]
    total_schemes_evaluated: int
    user_profile_summary: str
```

**Implementation**:
```python
# app/api/eligibility.py
from fastapi import APIRouter, Depends
from app.models.requests import EligibilityRequest
from app.models.responses import EligibilityResponse
from app.services.eligibility_engine import EligibilityEngine
from app.dependencies import get_eligibility_engine

router = APIRouter()

@router.post("/eligibility", response_model=EligibilityResponse)
async def check_eligibility(
    request: EligibilityRequest,
    engine: EligibilityEngine = Depends(get_eligibility_engine)
):
    # Convert request to UserProfile
    user_profile = UserProfile(**request.dict())
    
    # Evaluate eligibility
    matches = engine.evaluate_eligibility(user_profile)
    
    # Sort by confidence and take top 5
    top_matches = sorted(matches, key=lambda x: x.confidence, reverse=True)[:5]
    
    return EligibilityResponse(
        matches=top_matches,
        total_schemes_evaluated=len(matches),
        user_profile_summary=engine.generate_profile_summary(user_profile)
    )
```


#### 4.4.3 POST /api/analyze-document

**Purpose**: Process uploaded documents and extract key information

**Request**: Multipart form data with file upload

**Response Model**:
```python
class ExtractedInformation(BaseModel):
    dates: List[str] = []
    amounts: List[str] = []
    parties: List[str] = []
    deadlines: List[str] = []
    other: Dict[str, str] = {}

class DocumentAnalysisResponse(BaseModel):
    document_id: str
    document_type: str
    extracted_info: ExtractedInformation
    summary: str
    plain_language_explanation: str
    confidence: float = Field(ge=0.0, le=1.0)
    processing_time_seconds: float
    warnings: List[str] = []
```

**Implementation**:
```python
# app/api/document.py
from fastapi import APIRouter, UploadFile, File, HTTPException, Depends
from app.models.responses import DocumentAnalysisResponse
from app.services.document_analyzer import DocumentAnalyzer
from app.utils.validation import validate_file_type, validate_file_size
from app.dependencies import get_document_analyzer
import time
import uuid

router = APIRouter()

@router.post("/analyze-document", response_model=DocumentAnalysisResponse)
async def analyze_document(
    file: UploadFile = File(...),
    language: str = "en",
    analyzer: DocumentAnalyzer = Depends(get_document_analyzer)
):
    start_time = time.time()
    
    # Validate file
    if not validate_file_type(file.content_type):
        raise HTTPException(status_code=400, detail="Invalid file type")
    
    file_content = await file.read()
    if not validate_file_size(len(file_content)):
        raise HTTPException(status_code=400, detail="File too large")
    
    # Generate unique document ID
    doc_id = str(uuid.uuid4())
    
    try:
        # Save to temporary storage
        temp_path = f"/tmp/{doc_id}_{file.filename}"
        with open(temp_path, "wb") as f:
            f.write(file_content)
        
        # Analyze document
        result = analyzer.analyze_document(temp_path, language)
        
        # Cleanup
        os.remove(temp_path)
        
        processing_time = time.time() - start_time
        
        return DocumentAnalysisResponse(
            document_id=doc_id,
            document_type=result.document_type,
            extracted_info=result.extracted_info,
            summary=result.summary,
            plain_language_explanation=result.explanation,
            confidence=result.confidence,
            processing_time_seconds=processing_time,
            warnings=result.warnings
        )
    except Exception as e:
        raise HTTPException(status_code=500, detail=f"Document analysis failed: {str(e)}")
```


---

## 5. AI/ML Services

### 5.1 NLP Engine

**Purpose**: Handle language detection, intent classification, entity extraction, and response generation

**Implementation**:
```python
# app/services/nlp_engine.py
import re
from enum import Enum
from typing import Dict, List, Optional
from difflib import SequenceMatcher

class Intent(Enum):
    ELIGIBILITY_CHECK = "eligibility_check"
    SCHEME_INFO = "scheme_info"
    DOCUMENT_HELP = "document_help"
    GENERAL_QUESTION = "general_question"
    CLARIFICATION = "clarification"

class NLPEngine:
    def __init__(self):
        self.intent_patterns = self._load_intent_patterns()
        self.entity_patterns = self._load_entity_patterns()
        self.language_keywords = self._load_language_keywords()
    
    def detect_language(self, text: str) -> str:
        """Detect language from text using keyword matching"""
        # Check for Tamil Unicode range
        if re.search(r'[\u0B80-\u0BFF]', text):
            return 'ta'
        # Check for Hindi/Devanagari Unicode range
        if re.search(r'[\u0900-\u097F]', text):
            return 'hi'
        # Default to English
        return 'en'
    
    def classify_intent(self, text: str, language: str) -> Intent:
        """Classify user intent using keyword/regex patterns"""
        text_lower = text.lower()
        
        # Check each intent pattern
        for intent, patterns in self.intent_patterns.items():
            for pattern in patterns.get(language, []):
                if re.search(pattern, text_lower):
                    return intent
        
        return Intent.GENERAL_QUESTION
    
    def extract_entities(self, text: str, language: str) -> Dict[str, any]:
        """Extract entities like age, income, location from text"""
        entities = {}
        
        # Extract age
        age_match = re.search(r'\b(\d{1,3})\s*(years?|yrs?|வயது|साल)', text, re.IGNORECASE)
        if age_match:
            entities['age'] = int(age_match.group(1))
        
        # Extract income
        income_match = re.search(r'₹?\s*(\d+(?:,\d+)*(?:\.\d+)?)\s*(lakh|thousand|k|lakhs)?', text, re.IGNORECASE)
        if income_match:
            amount = float(income_match.group(1).replace(',', ''))
            multiplier = income_match.group(2)
            if multiplier and 'lakh' in multiplier.lower():
                amount *= 100000
            elif multiplier and ('thousand' in multiplier.lower() or 'k' in multiplier.lower()):
                amount *= 1000
            entities['income'] = amount
        
        # Extract location (simple keyword matching)
        # In production, use NER models
        location_keywords = ['chennai', 'delhi', 'mumbai', 'bangalore', 'hyderabad']
        for keyword in location_keywords:
            if keyword in text.lower():
                entities['location'] = keyword.title()
                break
        
        return entities
    
    def generate_response(self, intent: Intent, entities: Dict, context: Optional[Dict]) -> str:
        """Generate contextual response based on intent and entities"""
        if intent == Intent.ELIGIBILITY_CHECK:
            if not entities:
                return "I'd be happy to help you check your eligibility. Could you please tell me your age, income, and location?"
            return f"Based on your details, let me check which schemes you might be eligible for."
        
        elif intent == Intent.SCHEME_INFO:
            return "I can provide information about various government schemes. Which scheme would you like to know about?"
        
        elif intent == Intent.DOCUMENT_HELP:
            return "I can help you understand documents. Please upload the document you'd like me to analyze."
        
        else:
            return "I'm here to help you with government schemes and civic information. How can I assist you today?"
    
    def _load_intent_patterns(self) -> Dict[Intent, Dict[str, List[str]]]:
        """Load intent classification patterns for each language"""
        return {
            Intent.ELIGIBILITY_CHECK: {
                'en': [
                    r'eligible|qualify|can i get|am i entitled|do i qualify',
                    r'check.*eligibility|eligibility.*check'
                ],
                'hi': [
                    r'योग्य|पात्र|मिल सकता|हकदार',
                    r'पात्रता.*जांच'
                ],
                'ta': [
                    r'தகுதி|பெற முடியும்|உரிமை',
                    r'தகுதி.*சரிபார்'
                ]
            },
            Intent.SCHEME_INFO: {
                'en': [
                    r'what is|tell me about|information about|details of',
                    r'scheme|program|yojana'
                ],
                'hi': [
                    r'क्या है|बताओ|जानकारी|विवरण',
                    r'योजना|कार्यक्रम'
                ],
                'ta': [
                    r'என்ன|சொல்லுங்கள்|தகவல்',
                    r'திட்டம்|திட்டங்கள்'
                ]
            },
            Intent.DOCUMENT_HELP: {
                'en': [
                    r'document|paper|certificate|form',
                    r'understand.*document|explain.*document'
                ],
                'hi': [
                    r'दस्तावेज़|कागज|प्रमाणपत्र|फॉर्म',
                    r'समझाओ.*दस्तावेज़'
                ],
                'ta': [
                    r'ஆவணம்|சான்றிதழ்|படிவம்',
                    r'விளக்கு.*ஆவணம்'
                ]
            }
        }
    
    def _load_entity_patterns(self) -> Dict:
        """Load entity extraction patterns"""
        return {}
    
    def _load_language_keywords(self) -> Dict:
        """Load language-specific keywords"""
        return {}
```


### 5.2 Eligibility Engine

**Purpose**: Evaluate user eligibility using deterministic rules and fuzzy matching

**Implementation**:
```python
# app/services/eligibility_engine.py
from typing import List, Tuple
from difflib import SequenceMatcher
from app.models.domain import UserProfile, Scheme, SchemeMatch

class EligibilityEngine:
    def __init__(self, schemes: List[Scheme]):
        self.schemes = schemes
    
    def evaluate_eligibility(self, user_profile: UserProfile) -> List[SchemeMatch]:
        """Evaluate user against all schemes"""
        matches = []
        
        for scheme in self.schemes:
            is_eligible, confidence = self._evaluate_scheme(user_profile, scheme)
            
            if is_eligible or confidence > 0.5:
                explanation = self._generate_explanation(scheme, user_profile)
                matched_criteria = self._get_matched_criteria(scheme, user_profile)
                
                matches.append(SchemeMatch(
                    scheme_id=scheme.scheme_id,
                    scheme_name=scheme.name,
                    confidence=confidence,
                    explanation=explanation,
                    matched_criteria=matched_criteria,
                    benefits=scheme.benefits,
                    application_process=scheme.application_process,
                    estimated_benefit=self._estimate_benefit(scheme, user_profile)
                ))
        
        return matches
    
    def _evaluate_scheme(self, user: UserProfile, scheme: Scheme) -> Tuple[bool, float]:
        """Evaluate single scheme with deterministic and fuzzy logic"""
        scores = []
        
        # Deterministic rules
        if scheme.eligibility.min_age and user.age:
            if user.age < scheme.eligibility.min_age:
                return False, 0.0
            scores.append(1.0)
        
        if scheme.eligibility.max_age and user.age:
            if user.age > scheme.eligibility.max_age:
                return False, 0.0
            scores.append(1.0)
        
        if scheme.eligibility.max_income and user.income:
            if user.income > scheme.eligibility.max_income:
                return False, 0.0
            scores.append(1.0)
        
        # Fuzzy matching for occupation
        if scheme.eligibility.required_occupation and user.occupation:
            occ_score = self._fuzzy_match_occupation(
                user.occupation,
                scheme.eligibility.required_occupation
            )
            scores.append(occ_score)
            if occ_score < 0.3:
                return False, occ_score
        
        # Location matching
        if scheme.eligibility.required_location and user.location:
            if user.location.lower() in [loc.lower() for loc in scheme.eligibility.required_location]:
                scores.append(1.0)
            else:
                scores.append(0.0)
        
        # Calculate overall confidence
        if not scores:
            return True, 0.5  # No criteria specified
        
        confidence = sum(scores) / len(scores)
        is_eligible = confidence > 0.7
        
        return is_eligible, confidence
    
    def _fuzzy_match_occupation(self, user_occ: str, scheme_occs: List[str]) -> float:
        """Fuzzy match occupation using string similarity"""
        max_score = 0.0
        for scheme_occ in scheme_occs:
            score = SequenceMatcher(None, user_occ.lower(), scheme_occ.lower()).ratio()
            max_score = max(max_score, score)
        return max_score
    
    def _generate_explanation(self, scheme: Scheme, user: UserProfile) -> str:
        """Generate human-readable explanation"""
        reasons = []
        
        if scheme.eligibility.min_age and user.age:
            if user.age >= scheme.eligibility.min_age:
                reasons.append(f"Your age ({user.age}) meets the minimum requirement ({scheme.eligibility.min_age})")
        
        if scheme.eligibility.max_income and user.income:
            if user.income <= scheme.eligibility.max_income:
                reasons.append(f"Your income (₹{user.income:,.0f}) is within the limit (₹{scheme.eligibility.max_income:,.0f})")
        
        if not reasons:
            reasons.append("Based on the information provided, you may be eligible for this scheme")
        
        return ". ".join(reasons) + "."
    
    def _get_matched_criteria(self, scheme: Scheme, user: UserProfile) -> List[str]:
        """Get list of matched criteria"""
        matched = []
        
        if scheme.eligibility.min_age and user.age and user.age >= scheme.eligibility.min_age:
            matched.append(f"Age requirement (minimum {scheme.eligibility.min_age})")
        
        if scheme.eligibility.max_income and user.income and user.income <= scheme.eligibility.max_income:
            matched.append(f"Income requirement (maximum ₹{scheme.eligibility.max_income:,.0f})")
        
        return matched
    
    def _estimate_benefit(self, scheme: Scheme, user: UserProfile) -> Optional[str]:
        """Estimate benefit amount if applicable"""
        if scheme.estimated_benefit_amount:
            return f"Estimated benefit: ₹{scheme.estimated_benefit_amount:,.0f} (approximate)"
        return None
    
    def generate_profile_summary(self, user: UserProfile) -> str:
        """Generate summary of user profile"""
        parts = []
        if user.age:
            parts.append(f"Age: {user.age}")
        if user.income:
            parts.append(f"Income: ₹{user.income:,.0f}")
        if user.location:
            parts.append(f"Location: {user.location}")
        if user.occupation:
            parts.append(f"Occupation: {user.occupation}")
        
        return ", ".join(parts) if parts else "No profile information provided"
```


### 5.3 Document Analyzer (Donut Model)

**Purpose**: Process document images using Donut model for Visual Question Answering

**Implementation**:
```python
# app/services/document_analyzer.py
import torch
from transformers import DonutProcessor, VisionEncoderDecoderModel
from PIL import Image
import re
from typing import Dict, List

class DocumentAnalyzer:
    def __init__(self, model_name: str = "naver-clova-ix/donut-base-finetuned-docvqa"):
        self.device = "cuda" if torch.cuda.is_available() else "cpu"
        print(f"Loading Donut model on {self.device}...")
        
        self.processor = DonutProcessor.from_pretrained(model_name)
        self.model = VisionEncoderDecoderModel.from_pretrained(model_name)
        self.model.to(self.device)
        self.model.eval()
        
        print("Donut model loaded successfully")
    
    def preprocess_image(self, image_path: str) -> Image.Image:
        """Resize and normalize image for model input"""
        image = Image.open(image_path).convert("RGB")
        
        # Resize if too large (max 1024px)
        max_size = 1024
        if max(image.size) > max_size:
            ratio = max_size / max(image.size)
            new_size = tuple(int(dim * ratio) for dim in image.size)
            image = image.resize(new_size, Image.LANCZOS)
        
        return image
    
    def answer_question(self, image: Image.Image, question: str) -> str:
        """Use Donut to answer a question about the document"""
        # Prepare inputs
        pixel_values = self.processor(image, return_tensors="pt").pixel_values
        pixel_values = pixel_values.to(self.device)
        
        # Create task prompt
        task_prompt = f"<s_docvqa><s_question>{question}</s_question><s_answer>"
        decoder_input_ids = self.processor.tokenizer(
            task_prompt,
            add_special_tokens=False,
            return_tensors="pt"
        ).input_ids
        decoder_input_ids = decoder_input_ids.to(self.device)
        
        # Generate answer
        with torch.no_grad():
            outputs = self.model.generate(
                pixel_values,
                decoder_input_ids=decoder_input_ids,
                max_length=self.model.decoder.config.max_position_embeddings,
                pad_token_id=self.processor.tokenizer.pad_token_id,
                eos_token_id=self.processor.tokenizer.eos_token_id,
                use_cache=True,
                bad_words_ids=[[self.processor.tokenizer.unk_token_id]],
                return_dict_in_generate=True,
            )
        
        # Decode answer
        sequence = self.processor.batch_decode(outputs.sequences)[0]
        sequence = sequence.replace(self.processor.tokenizer.eos_token, "")
        sequence = sequence.replace(self.processor.tokenizer.pad_token, "")
        sequence = re.sub(r"<.*?>", "", sequence, count=1).strip()
        
        return sequence
    
    def classify_document_type(self, image: Image.Image) -> str:
        """Classify document type using VQA"""
        question = "What type of document is this?"
        answer = self.answer_question(image, question)
        
        # Map answer to document types
        doc_types = {
            'id': ['identity', 'id card', 'aadhar', 'passport', 'license'],
            'income': ['income', 'salary', 'tax', 'itr'],
            'certificate': ['certificate', 'proof', 'attestation'],
            'application': ['application', 'form', 'request'],
            'legal': ['legal', 'contract', 'agreement', 'notice']
        }
        
        answer_lower = answer.lower()
        for doc_type, keywords in doc_types.items():
            if any(keyword in answer_lower for keyword in keywords):
                return doc_type
        
        return 'unknown'
    
    def extract_information(self, image: Image.Image) -> Dict[str, List[str]]:
        """Extract key information from document"""
        extracted = {
            'dates': [],
            'amounts': [],
            'parties': [],
            'deadlines': []
        }
        
        # Ask specific questions
        questions = [
            ("What dates are mentioned in this document?", 'dates'),
            ("What amounts or monetary values are mentioned?", 'amounts'),
            ("Who are the parties involved?", 'parties'),
            ("Are there any deadlines mentioned?", 'deadlines')
        ]
        
        for question, key in questions:
            answer = self.answer_question(image, question)
            if answer and answer.lower() not in ['none', 'not mentioned', 'n/a']:
                extracted[key].append(answer)
        
        return extracted
    
    def generate_summary(self, image: Image.Image, doc_type: str) -> str:
        """Generate plain language summary of document"""
        question = "Summarize the main points of this document in simple language."
        summary = self.answer_question(image, question)
        return summary
    
    def analyze_document(self, image_path: str, language: str = 'en') -> Dict:
        """Complete document analysis pipeline"""
        # Preprocess image
        image = self.preprocess_image(image_path)
        
        # Classify document type
        doc_type = self.classify_document_type(image)
        
        # Extract information
        extracted_info = self.extract_information(image)
        
        # Generate summary
        summary = self.generate_summary(image, doc_type)
        
        # Generate plain language explanation
        explanation = self._generate_plain_language_explanation(
            doc_type, extracted_info, summary
        )
        
        return {
            'document_type': doc_type,
            'extracted_info': extracted_info,
            'summary': summary,
            'explanation': explanation,
            'confidence': 0.75,  # Placeholder
            'warnings': []
        }
    
    def _generate_plain_language_explanation(
        self, doc_type: str, extracted_info: Dict, summary: str
    ) -> str:
        """Convert technical information to plain language"""
        explanation = f"This appears to be a {doc_type} document. "
        
        if extracted_info['dates']:
            explanation += f"Important dates: {', '.join(extracted_info['dates'])}. "
        
        if extracted_info['amounts']:
            explanation += f"Monetary amounts: {', '.join(extracted_info['amounts'])}. "
        
        if extracted_info['deadlines']:
            explanation += f"Deadlines: {', '.join(extracted_info['deadlines'])}. "
        
        explanation += f"Summary: {summary}"
        
        return explanation
```


---

## 6. Data Models

### 6.1 Domain Models

```python
# app/models/domain.py
from pydantic import BaseModel, Field
from typing import Optional, List, Dict
from datetime import datetime

class UserProfile(BaseModel):
    """User profile for eligibility evaluation"""
    age: Optional[int] = Field(None, ge=0, le=150)
    income: Optional[float] = Field(None, ge=0)
    location: Optional[str] = Field(None, max_length=100)
    community: Optional[str] = Field(None, max_length=50)
    occupation: Optional[str] = Field(None, max_length=100)
    gender: Optional[str] = Field(None, pattern="^(male|female|other)$")
    disability: Optional[bool] = None
    additional_info: Optional[Dict] = {}

class EligibilityCriteria(BaseModel):
    """Eligibility criteria for a scheme"""
    min_age: Optional[int] = None
    max_age: Optional[int] = None
    max_income: Optional[float] = None
    min_income: Optional[float] = None
    required_location: Optional[List[str]] = None
    required_community: Optional[List[str]] = None
    required_occupation: Optional[List[str]] = None
    required_gender: Optional[str] = None
    requires_disability: Optional[bool] = None

class Scheme(BaseModel):
    """Government scheme model"""
    scheme_id: str
    name: str
    name_translations: Dict[str, str]  # {en, ta, hi}
    description: str
    description_translations: Dict[str, str]
    eligibility: EligibilityCriteria
    benefits: str
    benefits_translations: Dict[str, str]
    application_process: str
    application_process_translations: Dict[str, str]
    official_url: Optional[str] = None
    estimated_benefit_amount: Optional[float] = None
    category: str  # pension, education, health, agriculture, etc.

class ConversationContext(BaseModel):
    """Conversation context for maintaining state"""
    session_id: str
    user_profile: UserProfile
    previous_intents: List[str] = []
    conversation_history: List[Dict[str, str]] = []
    last_updated: datetime
    language: str = "en"
```

### 6.2 Request/Response Models

```python
# app/models/requests.py
from pydantic import BaseModel, Field
from typing import Optional, Dict

class ChatRequest(BaseModel):
    message: str = Field(..., min_length=1, max_length=1000)
    language: str = Field(..., pattern="^(en|ta|hi)$")
    session_id: Optional[str] = None
    context: Optional[Dict] = None

class EligibilityRequest(BaseModel):
    age: Optional[int] = Field(None, ge=0, le=150)
    income: Optional[float] = Field(None, ge=0)
    location: Optional[str] = Field(None, max_length=100)
    community: Optional[str] = Field(None, max_length=50)
    occupation: Optional[str] = Field(None, max_length=100)
    gender: Optional[str] = Field(None, pattern="^(male|female|other)$")
    disability: Optional[bool] = None
    additional_info: Optional[Dict] = {}
```

```python
# app/models/responses.py
from pydantic import BaseModel, Field
from typing import List, Optional, Dict
from datetime import datetime

class ChatResponse(BaseModel):
    response: str
    intent: str
    entities: Dict[str, any]
    session_id: str
    suggestions: Optional[List[str]] = None
    confidence: float = Field(ge=0.0, le=1.0)

class SchemeMatch(BaseModel):
    scheme_id: str
    scheme_name: str
    confidence: float = Field(ge=0.0, le=1.0)
    explanation: str
    matched_criteria: List[str]
    benefits: str
    application_process: str
    estimated_benefit: Optional[str] = None
    disclaimer: str = "This is guidance only, not legal or financial advice."

class EligibilityResponse(BaseModel):
    matches: List[SchemeMatch]
    total_schemes_evaluated: int
    user_profile_summary: str

class ExtractedInformation(BaseModel):
    dates: List[str] = []
    amounts: List[str] = []
    parties: List[str] = []
    deadlines: List[str] = []
    other: Dict[str, str] = {}

class DocumentAnalysisResponse(BaseModel):
    document_id: str
    document_type: str
    extracted_info: ExtractedInformation
    summary: str
    plain_language_explanation: str
    confidence: float = Field(ge=0.0, le=1.0)
    processing_time_seconds: float
    warnings: List[str] = []

class HealthResponse(BaseModel):
    status: str  # healthy, degraded, unhealthy
    models: Dict[str, bool]
    version: str
    uptime: float
    timestamp: datetime

class ErrorResponse(BaseModel):
    error: str
    detail: str
    timestamp: datetime
```


---

## 7. Security Design

### 7.1 Input Validation

**File Upload Validation**:
```python
# app/utils/validation.py
import magic
from app.config import settings

ALLOWED_MIME_TYPES = {
    'image/jpeg': [b'\xFF\xD8\xFF'],
    'image/png': [b'\x89\x50\x4E\x47'],
    'application/pdf': [b'%PDF']
}

def validate_file_type(content_type: str) -> bool:
    """Validate file type against allowed types"""
    return content_type in settings.ALLOWED_FILE_TYPES

def validate_file_magic_number(file_content: bytes) -> bool:
    """Validate file using magic number (file signature)"""
    mime = magic.from_buffer(file_content, mime=True)
    
    if mime not in ALLOWED_MIME_TYPES:
        return False
    
    # Check magic number
    for signature in ALLOWED_MIME_TYPES[mime]:
        if file_content.startswith(signature):
            return True
    
    return False

def validate_file_size(size_bytes: int) -> bool:
    """Validate file size"""
    max_size = settings.MAX_UPLOAD_SIZE_MB * 1024 * 1024
    return size_bytes <= max_size

def sanitize_input(text: str) -> str:
    """Sanitize user input to prevent injection attacks"""
    # Remove potentially dangerous characters
    dangerous_chars = ['<', '>', '"', "'", '&', ';', '|', '`']
    for char in dangerous_chars:
        text = text.replace(char, '')
    
    # Limit length
    return text[:1000]
```

### 7.2 Rate Limiting

```python
# app/utils/rate_limiter.py
from fastapi import HTTPException, Request
from collections import defaultdict
from datetime import datetime, timedelta
import asyncio

class RateLimiter:
    def __init__(self, requests_per_minute: int = 60):
        self.requests_per_minute = requests_per_minute
        self.requests = defaultdict(list)
        self.cleanup_task = None
    
    async def check_rate_limit(self, request: Request):
        """Check if request exceeds rate limit"""
        client_ip = request.client.host
        now = datetime.now()
        
        # Remove old requests
        self.requests[client_ip] = [
            req_time for req_time in self.requests[client_ip]
            if now - req_time < timedelta(minutes=1)
        ]
        
        # Check limit
        if len(self.requests[client_ip]) >= self.requests_per_minute:
            raise HTTPException(
                status_code=429,
                detail="Rate limit exceeded. Please try again later."
            )
        
        # Add current request
        self.requests[client_ip].append(now)
    
    async def cleanup_old_entries(self):
        """Periodically cleanup old entries"""
        while True:
            await asyncio.sleep(300)  # Every 5 minutes
            now = datetime.now()
            for ip in list(self.requests.keys()):
                self.requests[ip] = [
                    req_time for req_time in self.requests[ip]
                    if now - req_time < timedelta(minutes=1)
                ]
                if not self.requests[ip]:
                    del self.requests[ip]

rate_limiter = RateLimiter()
```

### 7.3 CORS Configuration

```python
# app/main.py
from fastapi.middleware.cors import CORSMiddleware

app.add_middleware(
    CORSMiddleware,
    allow_origins=[
        "http://localhost:5173",  # Development
        "https://yourdomain.com",  # Production
    ],
    allow_credentials=True,
    allow_methods=["GET", "POST"],  # Only allow necessary methods
    allow_headers=["*"],
    max_age=3600,  # Cache preflight requests for 1 hour
)
```

### 7.4 Data Privacy

**Document Cleanup**:
```python
# app/utils/cleanup.py
import os
import boto3
from datetime import datetime, timedelta
from app.config import settings

s3_client = boto3.client('s3', region_name=settings.AWS_REGION)

async def cleanup_expired_documents():
    """Delete documents older than expiry time"""
    bucket = settings.S3_BUCKET_NAME
    expiry_hours = settings.S3_DOCUMENT_EXPIRY_HOURS
    
    response = s3_client.list_objects_v2(Bucket=bucket)
    
    if 'Contents' not in response:
        return
    
    now = datetime.now()
    for obj in response['Contents']:
        last_modified = obj['LastModified'].replace(tzinfo=None)
        age = now - last_modified
        
        if age > timedelta(hours=expiry_hours):
            s3_client.delete_object(Bucket=bucket, Key=obj['Key'])
            print(f"Deleted expired document: {obj['Key']}")

def delete_local_temp_file(file_path: str):
    """Delete temporary file from local storage"""
    try:
        if os.path.exists(file_path):
            os.remove(file_path)
    except Exception as e:
        print(f"Error deleting temp file: {e}")
```


---

## 8. Deployment Architecture

### 8.1 AWS Infrastructure

**EC2 GPU Instance (g4dn.xlarge)**:
- Purpose: Run Donut model inference with GPU acceleration
- Specifications: 4 vCPUs, 16 GB RAM, 1 NVIDIA T4 GPU
- OS: Ubuntu 22.04 LTS
- Software: Python 3.10, PyTorch with CUDA support
- Auto-scaling: Based on CPU/GPU utilization

**Lambda Functions**:
- Purpose: Handle lightweight CPU inference and API requests
- Runtime: Python 3.10
- Memory: 2048 MB
- Timeout: 60 seconds
- Trigger: API Gateway

**S3 Bucket**:
- Purpose: Temporary document storage
- Lifecycle policy: Delete objects after 24 hours
- Encryption: AES-256 server-side encryption
- Access: Private with IAM role-based access

**CloudFront CDN**:
- Purpose: Serve static frontend assets
- Origin: S3 bucket with React build
- Caching: 1 hour for static assets
- Compression: Gzip enabled

**Application Load Balancer**:
- Purpose: Distribute traffic to EC2 instances
- Health checks: /api/health endpoint
- SSL/TLS: Certificate from AWS Certificate Manager
- Sticky sessions: Enabled for conversation context

### 8.2 Deployment Workflow

```yaml
# .github/workflows/deploy.yml
name: Deploy to AWS

on:
  push:
    branches: [main]

jobs:
  deploy-frontend:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      
      - name: Setup Node.js
        uses: actions/setup-node@v3
        with:
          node-version: '18'
      
      - name: Install dependencies
        run: cd frontend && npm install
      
      - name: Build
        run: cd frontend && npm run build
      
      - name: Deploy to S3
        run: |
          aws s3 sync frontend/dist s3://civic-ai-frontend --delete
          aws cloudfront create-invalidation --distribution-id ${{ secrets.CLOUDFRONT_ID }} --paths "/*"
  
  deploy-backend:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      
      - name: Build Docker image
        run: |
          cd backend
          docker build -t civic-ai-backend:latest .
      
      - name: Push to ECR
        run: |
          aws ecr get-login-password --region us-east-1 | docker login --username AWS --password-stdin ${{ secrets.ECR_REGISTRY }}
          docker tag civic-ai-backend:latest ${{ secrets.ECR_REGISTRY }}/civic-ai-backend:latest
          docker push ${{ secrets.ECR_REGISTRY }}/civic-ai-backend:latest
      
      - name: Deploy to EC2
        run: |
          aws ssm send-command \
            --instance-ids ${{ secrets.EC2_INSTANCE_ID }} \
            --document-name "AWS-RunShellScript" \
            --parameters 'commands=["docker pull ${{ secrets.ECR_REGISTRY }}/civic-ai-backend:latest", "docker stop civic-ai || true", "docker run -d --name civic-ai --gpus all -p 8000:8000 ${{ secrets.ECR_REGISTRY }}/civic-ai-backend:latest"]'
```

### 8.3 Docker Configuration

```dockerfile
# backend/Dockerfile
FROM nvidia/cuda:11.8.0-cudnn8-runtime-ubuntu22.04

# Install Python
RUN apt-get update && apt-get install -y \
    python3.10 \
    python3-pip \
    && rm -rf /var/lib/apt/lists/*

# Set working directory
WORKDIR /app

# Copy requirements
COPY requirements.txt .

# Install dependencies
RUN pip3 install --no-cache-dir -r requirements.txt

# Copy application code
COPY app/ ./app/

# Expose port
EXPOSE 8000

# Run application
CMD ["uvicorn", "app.main:app", "--host", "0.0.0.0", "--port", "8000"]
```

```
# backend/requirements.txt
fastapi==0.104.1
uvicorn[standard]==0.24.0
pydantic==2.5.0
pydantic-settings==2.1.0
python-multipart==0.0.6
torch==2.1.0
transformers==4.35.0
pillow==10.1.0
python-magic==0.4.27
boto3==1.29.0
```


---

## 9. Accessibility Implementation

### 9.1 ARIA Labels and Semantic HTML

```typescript
// components/VoiceInterface/VoiceInterface.tsx
export function VoiceInterface({ language, onTranscript }: VoiceInterfaceProps) {
  return (
    <div role="region" aria-label="Voice interaction controls">
      <button
        onClick={startListening}
        aria-label="Start voice input"
        aria-pressed={isListening}
        className="voice-button"
      >
        <MicrophoneIcon aria-hidden="true" />
        <span className="sr-only">
          {isListening ? 'Stop listening' : 'Start listening'}
        </span>
      </button>
      
      <div
        role="status"
        aria-live="polite"
        aria-atomic="true"
      >
        {transcript && <p>You said: {transcript}</p>}
      </div>
    </div>
  );
}
```

### 9.2 Keyboard Navigation

```typescript
// hooks/useKeyboardNavigation.ts
export function useKeyboardNavigation() {
  useEffect(() => {
    const handleKeyPress = (e: KeyboardEvent) => {
      // Ctrl+M: Toggle microphone
      if (e.ctrlKey && e.key === 'm') {
        e.preventDefault();
        toggleMicrophone();
      }
      
      // Ctrl+L: Change language
      if (e.ctrlKey && e.key === 'l') {
        e.preventDefault();
        openLanguageSelector();
      }
      
      // Escape: Stop voice playback
      if (e.key === 'Escape') {
        stopSpeaking();
      }
    };
    
    window.addEventListener('keydown', handleKeyPress);
    return () => window.removeEventListener('keydown', handleKeyPress);
  }, []);
}
```

### 9.3 High Contrast Mode

```css
/* styles/accessibility.css */
:root {
  --color-text: #000000;
  --color-background: #ffffff;
  --color-primary: #0066cc;
  --color-border: #cccccc;
}

@media (prefers-contrast: high) {
  :root {
    --color-text: #000000;
    --color-background: #ffffff;
    --color-primary: #0000ff;
    --color-border: #000000;
  }
  
  button {
    border: 2px solid var(--color-border);
  }
  
  .focus-visible {
    outline: 3px solid var(--color-primary);
    outline-offset: 2px;
  }
}

/* Screen reader only content */
.sr-only {
  position: absolute;
  width: 1px;
  height: 1px;
  padding: 0;
  margin: -1px;
  overflow: hidden;
  clip: rect(0, 0, 0, 0);
  white-space: nowrap;
  border-width: 0;
}

/* Focus indicators */
*:focus-visible {
  outline: 2px solid var(--color-primary);
  outline-offset: 2px;
}

/* Large touch targets */
button, a, input {
  min-height: 44px;
  min-width: 44px;
  padding: 12px;
}
```

### 9.4 Skip Links

```typescript
// components/Accessibility/SkipLinks.tsx
export function SkipLinks() {
  return (
    <div className="skip-links">
      <a href="#main-content" className="skip-link">
        Skip to main content
      </a>
      <a href="#voice-controls" className="skip-link">
        Skip to voice controls
      </a>
      <a href="#language-selector" className="skip-link">
        Skip to language selector
      </a>
    </div>
  );
}
```

```css
.skip-link {
  position: absolute;
  top: -40px;
  left: 0;
  background: var(--color-primary);
  color: white;
  padding: 8px;
  text-decoration: none;
  z-index: 100;
}

.skip-link:focus {
  top: 0;
}
```

---

## 10. Performance Optimization

### 10.1 Frontend Optimization

**Code Splitting**:
```typescript
// App.tsx
import { lazy, Suspense } from 'react';

const ChatInterface = lazy(() => import('./components/ChatInterface'));
const DocumentUpload = lazy(() => import('./components/DocumentUpload'));

function App() {
  return (
    <Suspense fallback={<LoadingSpinner />}>
      <Routes>
        <Route path="/" element={<ChatInterface />} />
        <Route path="/document" element={<DocumentUpload />} />
      </Routes>
    </Suspense>
  );
}
```

**Image Optimization**:
```typescript
// utils/imageOptimization.ts
export async function optimizeImage(file: File): Promise<Blob> {
  return new Promise((resolve) => {
    const reader = new FileReader();
    reader.onload = (e) => {
      const img = new Image();
      img.onload = () => {
        const canvas = document.createElement('canvas');
        const ctx = canvas.getContext('2d')!;
        
        // Resize if too large
        const maxSize = 1024;
        let width = img.width;
        let height = img.height;
        
        if (width > maxSize || height > maxSize) {
          if (width > height) {
            height = (height / width) * maxSize;
            width = maxSize;
          } else {
            width = (width / height) * maxSize;
            height = maxSize;
          }
        }
        
        canvas.width = width;
        canvas.height = height;
        ctx.drawImage(img, 0, 0, width, height);
        
        canvas.toBlob((blob) => resolve(blob!), 'image/jpeg', 0.85);
      };
      img.src = e.target!.result as string;
    };
    reader.readAsDataURL(file);
  });
}
```

### 10.2 Backend Optimization

**Model Caching**:
```python
# app/services/model_cache.py
from functools import lru_cache

@lru_cache(maxsize=1)
def get_document_analyzer():
    """Singleton pattern for model loading"""
    return DocumentAnalyzer()

@lru_cache(maxsize=1)
def get_nlp_engine():
    """Singleton pattern for NLP engine"""
    return NLPEngine()
```

**Database Query Optimization**:
```python
# app/services/scheme_service.py
from functools import lru_cache
import json

class SchemeService:
    def __init__(self):
        self._schemes = None
    
    @property
    def schemes(self):
        """Lazy load schemes data"""
        if self._schemes is None:
            with open('app/data/schemes.json', 'r') as f:
                self._schemes = json.load(f)
        return self._schemes
    
    @lru_cache(maxsize=128)
    def get_scheme_by_id(self, scheme_id: str):
        """Cache frequently accessed schemes"""
        return next((s for s in self.schemes if s['scheme_id'] == scheme_id), None)
```

**Response Compression**:
```python
# app/main.py
from fastapi.middleware.gzip import GZipMiddleware

app.add_middleware(GZipMiddleware, minimum_size=1000)
```


---

## 11. Testing Strategy

### 11.1 Frontend Testing

**Unit Tests (Vitest)**:
```typescript
// components/VoiceInterface/VoiceInterface.test.tsx
import { describe, it, expect, vi } from 'vitest';
import { render, screen, fireEvent } from '@testing-library/react';
import { VoiceInterface } from './VoiceInterface';

describe('VoiceInterface', () => {
  it('should start listening when button is clicked', () => {
    const onTranscript = vi.fn();
    render(<VoiceInterface language="en" onTranscript={onTranscript} />);
    
    const button = screen.getByLabelText('Start voice input');
    fireEvent.click(button);
    
    expect(button).toHaveAttribute('aria-pressed', 'true');
  });
  
  it('should call onTranscript with recognized text', async () => {
    const onTranscript = vi.fn();
    const { rerender } = render(
      <VoiceInterface language="en" onTranscript={onTranscript} />
    );
    
    // Simulate speech recognition
    // ... test implementation
  });
});
```

**Accessibility Tests**:
```typescript
// tests/accessibility.test.tsx
import { axe, toHaveNoViolations } from 'jest-axe';
import { render } from '@testing-library/react';
import { App } from '../App';

expect.extend(toHaveNoViolations);

describe('Accessibility', () => {
  it('should have no accessibility violations', async () => {
    const { container } = render(<App />);
    const results = await axe(container);
    expect(results).toHaveNoViolations();
  });
});
```

### 11.2 Backend Testing

**Unit Tests (pytest)**:
```python
# tests/test_nlp_engine.py
import pytest
from app.services.nlp_engine import NLPEngine, Intent

@pytest.fixture
def nlp_engine():
    return NLPEngine()

def test_language_detection_english(nlp_engine):
    text = "What schemes am I eligible for?"
    language = nlp_engine.detect_language(text)
    assert language == 'en'

def test_language_detection_hindi(nlp_engine):
    text = "मैं किस योजना के लिए पात्र हूं?"
    language = nlp_engine.detect_language(text)
    assert language == 'hi'

def test_intent_classification_eligibility(nlp_engine):
    text = "Am I eligible for old age pension?"
    intent = nlp_engine.classify_intent(text, 'en')
    assert intent == Intent.ELIGIBILITY_CHECK

def test_entity_extraction_age(nlp_engine):
    text = "I am 65 years old"
    entities = nlp_engine.extract_entities(text, 'en')
    assert entities['age'] == 65

def test_entity_extraction_income(nlp_engine):
    text = "My income is 2 lakh per year"
    entities = nlp_engine.extract_entities(text, 'en')
    assert entities['income'] == 200000
```

**Integration Tests**:
```python
# tests/test_api.py
from fastapi.testclient import TestClient
from app.main import app

client = TestClient(app)

def test_chat_endpoint():
    response = client.post(
        "/api/chat",
        json={
            "message": "What schemes are available?",
            "language": "en"
        }
    )
    assert response.status_code == 200
    data = response.json()
    assert "response" in data
    assert "intent" in data

def test_eligibility_endpoint():
    response = client.post(
        "/api/eligibility",
        json={
            "age": 65,
            "income": 150000,
            "location": "Chennai"
        }
    )
    assert response.status_code == 200
    data = response.json()
    assert "matches" in data
    assert len(data["matches"]) > 0

def test_document_upload_invalid_type():
    response = client.post(
        "/api/analyze-document",
        files={"file": ("test.txt", b"test content", "text/plain")}
    )
    assert response.status_code == 400
```

### 11.3 End-to-End Testing

**Playwright Tests**:
```typescript
// e2e/voice-interaction.spec.ts
import { test, expect } from '@playwright/test';

test('voice interaction flow', async ({ page }) => {
  await page.goto('http://localhost:5173');
  
  // Check voice button is present
  const voiceButton = page.getByLabel('Start voice input');
  await expect(voiceButton).toBeVisible();
  
  // Click voice button
  await voiceButton.click();
  await expect(voiceButton).toHaveAttribute('aria-pressed', 'true');
  
  // Type message as fallback
  const input = page.getByPlaceholder('Type your message');
  await input.fill('What schemes am I eligible for?');
  await input.press('Enter');
  
  // Wait for response
  await expect(page.getByText(/eligible/i)).toBeVisible({ timeout: 5000 });
});

test('document upload flow', async ({ page }) => {
  await page.goto('http://localhost:5173/document');
  
  // Upload file
  const fileInput = page.locator('input[type="file"]');
  await fileInput.setInputFiles('tests/fixtures/sample-document.jpg');
  
  // Wait for analysis
  await expect(page.getByText(/Document Type/i)).toBeVisible({ timeout: 15000 });
  await expect(page.getByText(/Extracted Information/i)).toBeVisible();
});
```

---

## 12. Monitoring and Logging

### 12.1 Application Logging

```python
# app/utils/logger.py
import logging
import json
from datetime import datetime

class JSONFormatter(logging.Formatter):
    def format(self, record):
        log_data = {
            'timestamp': datetime.utcnow().isoformat(),
            'level': record.levelname,
            'message': record.getMessage(),
            'module': record.module,
            'function': record.funcName,
        }
        
        if record.exc_info:
            log_data['exception'] = self.formatException(record.exc_info)
        
        return json.dumps(log_data)

def setup_logging():
    logger = logging.getLogger('civic_ai')
    logger.setLevel(logging.INFO)
    
    handler = logging.StreamHandler()
    handler.setFormatter(JSONFormatter())
    logger.addHandler(handler)
    
    return logger

logger = setup_logging()
```

### 12.2 Performance Monitoring

```python
# app/middleware/monitoring.py
from fastapi import Request
import time
from app.utils.logger import logger

async def log_requests(request: Request, call_next):
    start_time = time.time()
    
    response = await call_next(request)
    
    process_time = time.time() - start_time
    
    logger.info({
        'path': request.url.path,
        'method': request.method,
        'status_code': response.status_code,
        'process_time': process_time,
        'client_ip': request.client.host
    })
    
    response.headers["X-Process-Time"] = str(process_time)
    return response
```

### 12.3 Error Tracking

```python
# app/utils/error_handler.py
from fastapi import Request, HTTPException
from fastapi.responses import JSONResponse
from app.utils.logger import logger
from datetime import datetime

async def global_exception_handler(request: Request, exc: Exception):
    logger.error({
        'error_type': type(exc).__name__,
        'error_message': str(exc),
        'path': request.url.path,
        'method': request.method,
        'client_ip': request.client.host
    })
    
    return JSONResponse(
        status_code=500,
        content={
            'error': 'Internal Server Error',
            'detail': 'An unexpected error occurred',
            'timestamp': datetime.utcnow().isoformat()
        }
    )
```

---

## 13. Future Enhancements

### 13.1 Advanced NLP (Phase 2)

- Replace keyword-based intent classification with transformer models (BERT/RoBERTa)
- Implement Named Entity Recognition (NER) for better entity extraction
- Add sentiment analysis for user feedback
- Support for more languages (Bengali, Telugu, Marathi)

### 13.2 Personalization (Phase 3)

- User accounts and authentication
- Personalized scheme recommendations based on history
- Save and resume conversations
- Notification system for scheme updates

### 13.3 Integration (Phase 4)

- Integration with government databases for real-time verification
- API integration with application portals
- Blockchain-based document verification
- Video call support for assisted applications

### 13.4 Mobile Apps (Phase 5)

- Native iOS app with Swift
- Native Android app with Kotlin
- Offline mode with local processing
- Push notifications for scheme deadlines

---

## 14. Conclusion

This design document provides a comprehensive blueprint for building the Voice-First Multilingual Civic AI Assistant. The architecture prioritizes accessibility, security, and scalability while maintaining simplicity in implementation.

Key design decisions:
- Voice-first interaction with Web Speech API
- Keyword-based NLP for v1 (scalable to transformers)
- Donut model for document understanding
- FastAPI for high-performance backend
- AWS infrastructure for scalability
- Comprehensive accessibility features

The modular design allows for incremental development and easy integration of advanced features in future phases.
