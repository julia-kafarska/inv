# Investigative Knowledge Graph System

## Comprehensive Architecture Guide

A unified intelligence platform for building temporal knowledge graphs from heterogeneous data sources—documents, communications, images, video, and audio—enabling investigators to discover connections, track entities over time, and surface hidden relationships.

---

## Table of Contents

1. [Executive Summary](#executive-summary)
2. [System Overview](#system-overview)
3. [Core Architecture](#core-architecture)
4. [Data Models](#data-models)
5. [Document Processing Pipeline](#document-processing-pipeline)
6. [Multimedia Processing](#multimedia-processing)
7. [Entity Extraction & Resolution](#entity-extraction--resolution)
8. [Event Modeling](#event-modeling)
9. [Temporal Relationships](#temporal-relationships)
10. [Tagging & Categorization](#tagging--categorization)
11. [Graph Schema](#graph-schema)
12. [Graph Updates & Maintenance](#graph-updates--maintenance)
13. [Query Intelligence](#query-intelligence)
14. [Timeline Visualization](#timeline-visualization)
15. [Unified Graph-Timeline View](#unified-graph-timeline-view)
16. [Domain Configurations](#domain-configurations)
17. [Local Deployment](#local-deployment)
18. [API Reference](#api-reference)
19. [Appendices](#appendices)

---

## Executive Summary

### Purpose

The Investigative Knowledge Graph System transforms unstructured data into an interconnected intelligence network. It enables analysts to:

- **Discover hidden connections** between people, organizations, and events
- **Track entity evolution** over time with full temporal context
- **Process any media type** including documents, images, video, and audio
- **Query naturally** using plain language questions
- **Maintain evidence chains** linking all facts to source materials

### Key Capabilities

| Capability | Description |
|------------|-------------|
| **Multi-Source Ingestion** | Process documents, emails, images, video, audio |
| **Entity Resolution** | Identify same entity across different names, faces, voices |
| **Temporal Analysis** | Track changes and relationships over time |
| **Relationship Discovery** | Surface direct and indirect connections |
| **Natural Language Query** | Ask questions in plain English |
| **Evidence Tracking** | Every fact linked to source material |
| **Incremental Updates** | Efficiently process new and modified data |

### Target Use Cases

- Financial crime investigation
- Corporate intelligence & due diligence
- Legal discovery & litigation support
- Journalism & OSINT research
- Compliance monitoring
- Insurance fraud detection
- Law enforcement intelligence

---

## System Overview

### High-Level Architecture

```mermaid
flowchart TB
    subgraph Sources["Data Sources"]
        DOC[Documents]
        EMAIL[Communications]
        IMG[Images]
        VID[Video]
        AUD[Audio]
        EXT[External Feeds]
    end

    subgraph Ingestion["Ingestion Layer"]
        WATCH[File Monitor]
        QUEUE[Job Queue]
        ROUTE[Type Router]
    end

    subgraph Processing["Processing Layer"]
        TEXT_PROC[Text Processor]
        MEDIA_PROC[Media Processor]
        EXTRACT[Extraction Engine]
        RESOLVE[Entity Resolution]
    end

    subgraph Intelligence["Intelligence Layer"]
        GRAPH[(Knowledge Graph)]
        VECTOR[(Vector Index)]
        MEDIA_STORE[(Media Store)]
        CHANGELOG[(Audit Log)]
    end

    subgraph Analysis["Analysis Layer"]
        QUERY[Query Engine]
        TIMELINE[Timeline Builder]
        NETWORK[Network Analysis]
        ALERTS[Alert Engine]
    end

    subgraph Interface["User Interface"]
        SEARCH[Search Interface]
        VIS[Visualization]
        REPORT[Reporting]
        API[API Access]
    end

    Sources --> Ingestion
    Ingestion --> Processing
    Processing --> Intelligence
    Intelligence --> Analysis
    Analysis --> Interface
```

### Design Principles

1. **Evidence-First**: Every fact traces to source material
2. **Temporal-Native**: All data carries time context
3. **Entity-Centric**: People, orgs, and things are first-class citizens
4. **Event-Driven**: Actions and occurrences connect entities
5. **Non-Destructive**: Updates preserve history, never delete
6. **Multi-Modal**: Text, image, video, audio unified in one graph
7. **Queryable**: Natural language access to all intelligence

---

## Core Architecture

### Component Architecture

```mermaid
flowchart LR
    subgraph Ingestion["Ingestion"]
        A[File Watcher]
        B[Webhook Receiver]
        C[API Endpoint]
        D[Job Queue]
    end

    subgraph Processing["Processing"]
        E[Document Parser]
        F[Media Analyzer]
        G[Entity Extractor]
        H[Event Detector]
        I[Relationship Extractor]
    end

    subgraph Resolution["Resolution"]
        J[Entity Resolver]
        K[Face Matcher]
        L[Voice Matcher]
        M[Alias Manager]
        N[Conflict Handler]
    end

    subgraph Storage["Storage"]
        O[(Neo4j Graph)]
        P[(Vector Store)]
        Q[(Object Store)]
        R[(Change Log)]
    end

    A & B & C --> D
    D --> E & F
    E & F --> G & H & I
    G & H & I --> J & K & L
    J & K & L --> M & N
    M & N --> O & P & Q & R
```

### Data Flow

```mermaid
sequenceDiagram
    participant S as Source
    participant Q as Queue
    participant P as Processor
    participant E as Extractor
    participant R as Resolver
    participant G as Graph
    participant V as Vectors
    participant L as Log

    S->>Q: New/Modified File
    Q->>P: Dequeue Job
    P->>P: Parse Content
    P->>E: Extract Entities/Events
    E->>R: Resolve Entities
    R->>R: Match/Merge/Create
    R->>G: Update Graph
    R->>V: Update Embeddings
    R->>L: Record Changes
    L-->>S: Acknowledge Complete
```

---

## Data Models

### Core Entity Model

```mermaid
erDiagram
    ENTITY {
        string id PK
        string canonical_name
        string type
        string[] aliases
        datetime first_seen
        datetime last_seen
        float[] embedding
        json metadata
    }

    EVENT {
        string id PK
        datetime timestamp
        string precision
        string type
        string subtype
        string title
        text description
        float confidence
        float[] embedding
    }

    DOCUMENT {
        string id PK
        string path
        string content_hash
        string doc_type
        datetime created_at
        datetime ingested_at
        json metadata
    }

    MEDIA_ASSET {
        string id PK
        string type
        string path
        int duration_seconds
        json dimensions
        json exif_data
        datetime captured_at
    }

    PARTICIPATION {
        string role
        float confidence
        json attributes
    }

    EVIDENCE {
        string source_type
        string source_id
        string excerpt
        float confidence
    }

    ENTITY ||--o{ PARTICIPATION : "participates"
    PARTICIPATION }o--|| EVENT : "in"
    EVENT ||--o{ EVIDENCE : "supported_by"
    EVIDENCE }o--|| DOCUMENT : "from"
    EVIDENCE }o--|| MEDIA_ASSET : "from"
    ENTITY ||--o{ EVIDENCE : "mentioned_in"
```

### Entity Types

```mermaid
mindmap
  root((Entities))
    Person
      Name
      Aliases
      Face Embeddings
      Voice Embeddings
      Biographic Data
    Organization
      Legal Name
      DBA Names
      Registration Info
      Hierarchy
    Location
      Address
      Coordinates
      Type
    Asset
      Financial Account
      Vehicle
      Property
      Device
    Communication
      Email Address
      Phone Number
      Social Handle
    Document
      Contract
      Report
      Filing
```

### Temporal Attributes

```mermaid
erDiagram
    ENTITY ||--o{ TEMPORAL_ATTRIBUTE : "has"
    
    TEMPORAL_ATTRIBUTE {
        string id PK
        string entity_id FK
        string attribute_key
        string attribute_value
        datetime valid_from
        datetime valid_to
        string[] evidence_ids
        float confidence
    }
```

Example temporal attributes:
- Person's employer (changes over time)
- Person's address (changes over time)  
- Person's role/title (changes over time)
- Organization's status (active → dissolved)
- Asset ownership (transfers between entities)

---

## Document Processing Pipeline

### Supported Formats

| Category | Formats | Extraction Method |
|----------|---------|-------------------|
| Text Documents | PDF, DOCX, DOC, TXT, RTF | Direct parsing |
| Spreadsheets | XLSX, XLS, CSV | Structured extraction |
| Presentations | PPTX, PPT | Slide-by-slide extraction |
| Email | EML, MSG, MBOX, PST | Header + body + attachments |
| Web | HTML, MHT | Article extraction |
| Markup | MD, JSON, XML | Structure-aware parsing |
| Scanned | PDF (image), TIFF, PNG | OCR pipeline |

### Processing Pipeline

```mermaid
flowchart TD
    subgraph Intake["1. Intake"]
        INPUT[Input File]
        DETECT[Format Detection]
        HASH[Content Hash]
        DEDUP[Deduplication Check]
    end

    subgraph Parse["2. Parse"]
        ROUTE{Route by Type}
        PDF[PDF Parser]
        OFFICE[Office Parser]
        EMAIL_P[Email Parser]
        OCR[OCR Pipeline]
    end

    subgraph Clean["3. Clean"]
        STRIP[Strip Boilerplate]
        NORMALIZE[Normalize Text]
        STRUCTURE[Preserve Structure]
        LANGUAGE[Language Detection]
    end

    subgraph Chunk["4. Chunk"]
        SEGMENT[Semantic Segmentation]
        HIERARCHY[Build Hierarchy]
        OVERLAP[Add Overlap]
        EMBED[Generate Embeddings]
    end

    INPUT --> DETECT --> HASH --> DEDUP
    DEDUP -->|New| ROUTE
    DEDUP -->|Exists| SKIP[Skip/Update]
    
    ROUTE -->|PDF| PDF
    ROUTE -->|Office| OFFICE
    ROUTE -->|Email| EMAIL_P
    ROUTE -->|Scanned| OCR
    
    PDF & OFFICE & EMAIL_P & OCR --> STRIP
    STRIP --> NORMALIZE --> STRUCTURE --> LANGUAGE
    LANGUAGE --> SEGMENT --> HIERARCHY --> OVERLAP --> EMBED
```

### Chunk Schema

```
Chunk:
  id: unique identifier
  doc_id: parent document reference
  content: text content
  position: order in document
  section_path: ["Chapter 1", "Section A", "Paragraph 3"]
  chunk_type: paragraph | heading | table | list
  char_range: {start: 0, end: 500}
  embedding: vector[768]
  metadata:
    page_number: int
    has_tables: boolean
    has_images: boolean
    language: string
```

### Email Processing Detail

```mermaid
flowchart TD
    EMAIL[Email File] --> PARSE_HDR[Parse Headers]
    EMAIL --> PARSE_BODY[Parse Body]
    EMAIL --> PARSE_ATTACH[Parse Attachments]
    
    PARSE_HDR --> EXTRACT_META[Extract Metadata]
    EXTRACT_META --> FROM[From Address/Name]
    EXTRACT_META --> TO[To/CC/BCC]
    EXTRACT_META --> DATE[Date/Time]
    EXTRACT_META --> SUBJECT[Subject]
    EXTRACT_META --> THREAD[Thread ID / References]
    
    PARSE_BODY --> BODY_TYPE{Body Type}
    BODY_TYPE -->|Plain| PLAIN_TEXT[Plain Text]
    BODY_TYPE -->|HTML| HTML_EXTRACT[HTML Extraction]
    BODY_TYPE -->|Both| PREFER_PLAIN[Prefer Plain, Fallback HTML]
    
    PARSE_ATTACH --> ATTACH_LOOP[For Each Attachment]
    ATTACH_LOOP --> RECURSIVE[Recursive Processing]
    RECURSIVE --> LINK[Link to Parent Email]
    
    FROM & TO --> CREATE_ENTITIES[Create/Link Person Entities]
    DATE --> CREATE_EVENT[Create Email Event]
    PLAIN_TEXT & HTML_EXTRACT & PREFER_PLAIN --> ENTITY_EXTRACT[Entity Extraction]
    
    CREATE_ENTITIES --> GRAPH[(Graph)]
    CREATE_EVENT --> GRAPH
    ENTITY_EXTRACT --> GRAPH
    LINK --> GRAPH
```

---

## Multimedia Processing

### Media Processing Overview

```mermaid
flowchart TD
    subgraph Input["Media Input"]
        IMG[Images]
        VID[Videos]
        AUD[Audio]
        SCAN[Scanned Docs]
    end

    subgraph Preprocessing["Preprocessing"]
        IMG --> IMG_NORM[Normalize/Enhance]
        VID --> VID_SPLIT[Split Frames + Audio]
        AUD --> AUD_NORM[Normalize Audio]
        SCAN --> SCAN_CLEAN[Deskew/Clean]
        
        VID_SPLIT --> KEYFRAME[Keyframe Extraction]
        VID_SPLIT --> AUD_TRACK[Audio Track]
        AUD_TRACK --> AUD_NORM
    end

    subgraph Extraction["Content Extraction"]
        IMG_NORM --> VISION[Vision Analysis]
        IMG_NORM --> OCR[OCR]
        IMG_NORM --> FACE_D[Face Detection]
        IMG_NORM --> OBJ_D[Object Detection]
        
        KEYFRAME --> VISION
        KEYFRAME --> FACE_D
        KEYFRAME --> SCENE[Scene Detection]
        
        AUD_NORM --> TRANSCRIBE[Transcription]
        AUD_NORM --> DIARIZE[Speaker Diarization]
        
        SCAN_CLEAN --> OCR
    end

    subgraph Integration["Graph Integration"]
        OCR --> ENTITY_EXT[Entity Extraction]
        VISION --> ENTITY_EXT
        TRANSCRIBE --> ENTITY_EXT
        
        FACE_D --> FACE_MATCH[Face Matching]
        DIARIZE --> VOICE_MATCH[Voice Matching]
        
        ENTITY_EXT --> RESOLVE[Entity Resolution]
        FACE_MATCH --> RESOLVE
        VOICE_MATCH --> RESOLVE
        
        RESOLVE --> GRAPH[(Knowledge Graph)]
    end
```

### Image Processing

```mermaid
flowchart TD
    IMAGE[Input Image] --> CLASSIFY{Image Type?}
    
    CLASSIFY -->|Document| DOC_PATH[Document Path]
    CLASSIFY -->|Photograph| PHOTO_PATH[Photo Path]
    CLASSIFY -->|Diagram| DIAGRAM_PATH[Diagram Path]
    CLASSIFY -->|Screenshot| SCREEN_PATH[Screenshot Path]
    
    subgraph DocProc["Document Image Processing"]
        DOC_PATH --> DOC_OCR[OCR with Layout]
        DOC_OCR --> DOC_STRUCT[Structured Text]
        DOC_STRUCT --> DOC_EXTRACT[Standard Text Pipeline]
    end
    
    subgraph PhotoProc["Photograph Processing"]
        PHOTO_PATH --> EXIF[EXIF Extraction]
        PHOTO_PATH --> FACE_DETECT[Face Detection]
        PHOTO_PATH --> SCENE_CLASS[Scene Classification]
        PHOTO_PATH --> OBJ_DETECT[Object Detection]
        PHOTO_PATH --> VISION_DESC[Vision Description]
        
        EXIF --> GEO[Geolocation]
        EXIF --> TIMESTAMP[Timestamp]
        
        FACE_DETECT --> FACE_EMBED[Face Embeddings]
        FACE_EMBED --> FACE_LOOKUP[Match Known Faces]
    end
    
    subgraph DiagramProc["Diagram Processing"]
        DIAGRAM_PATH --> DIAG_VISION[Vision Analysis]
        DIAGRAM_PATH --> DIAG_OCR[OCR Labels]
        DIAG_VISION --> STRUCT_EXTRACT[Structure Extraction]
        DIAG_OCR --> STRUCT_EXTRACT
    end
    
    subgraph ScreenProc["Screenshot Processing"]
        SCREEN_PATH --> SCREEN_OCR[OCR]
        SCREEN_PATH --> UI_DETECT[UI Element Detection]
        SCREEN_OCR --> APP_CONTEXT[Application Context]
    end
```

### Image Extraction Outputs

| Image Type | Extractions | Graph Entities/Events |
|------------|-------------|----------------------|
| **Photo with people** | Faces, EXIF, scene | Person entities (via face match), Location, "photographed_at" event |
| **Photo with location** | EXIF GPS, landmarks | Location entity, "taken_at" relationship |
| **Document scan** | OCR text, layout | Same as text documents |
| **Screenshot** | OCR, app context | Referenced entities, potential evidence |
| **ID document** | OCR, face, data fields | Person entity with attributes |
| **Receipt/invoice** | OCR, structured data | Transaction event, amount, parties |
| **Whiteboard** | OCR, diagram analysis | Meeting content, decisions |
| **Map/diagram** | Labels, structure | Locations, relationships shown |

### Video Processing

```mermaid
flowchart TD
    VIDEO[Input Video] --> META[Extract Metadata]
    VIDEO --> SPLIT[Split Streams]
    
    META --> DURATION[Duration/Format]
    META --> VID_DATE[Creation Date]
    META --> VID_LOC[GPS Location]
    
    SPLIT --> AUDIO_S[Audio Stream]
    SPLIT --> VIDEO_S[Video Stream]
    
    subgraph AudioProc["Audio Processing"]
        AUDIO_S --> TRANS[Transcription]
        AUDIO_S --> DIAR[Speaker Diarization]
        
        TRANS --> SEGMENTS[Timestamped Text]
        DIAR --> SPEAKERS[Speaker Labels]
        
        SEGMENTS --> ALIGN[Align Speakers]
        SPEAKERS --> ALIGN
        
        ALIGN --> DIALOGUE[Speaker: Text @ Timestamp]
    end
    
    subgraph VideoProc["Video Processing"]
        VIDEO_S --> SAMPLE[Frame Sampling]
        SAMPLE --> KEY[Keyframe Detection]
        
        KEY --> SCENE_CHG[Scene Changes]
        KEY --> FACE_TRACK[Face Tracking]
        KEY --> SLIDE_DET[Slide Detection]
        KEY --> ACTIVITY[Activity Recognition]
        
        FACE_TRACK --> FACE_CLUSTER[Cluster Faces]
        FACE_CLUSTER --> MATCH_SPEAK[Match to Speakers]
        
        SLIDE_DET --> SLIDE_OCR[OCR Slides]
    end
    
    subgraph Output["Graph Output"]
        DIALOGUE --> EVENTS[Segment Events]
        MATCH_SPEAK --> EVENTS
        SLIDE_OCR --> EVENTS
        SCENE_CHG --> CHAPTERS[Chapter Markers]
        
        EVENTS --> GRAPH[(Knowledge Graph)]
        CHAPTERS --> GRAPH
    end
```

### Video → Graph Mapping Example

```
Input: "Board_Meeting_2024-01-15.mp4"
Duration: 1 hour 23 minutes
Detected: 6 faces, 5 distinct voices

Graph Output:

EVENT: Board Meeting
├── type: meeting
├── timestamp: 2024-01-15 09:00
├── duration: 83 minutes
├── location: Conference Room A (from audio mention)
└── source: video_001

PARTICIPANTS (linked to existing entities):
├── John Smith (CEO) - face + voice matched
├── Jane Doe (CFO) - face + voice matched  
├── Unknown Male #1 - face captured, pending ID
└── Phone Participant - voice only, name mentioned "Bob from Legal"

SUB-EVENTS (from transcript):
├── [00:05:00] Financial Review
│   ├── speaker: Jane Doe
│   └── mentions: Q4 revenue, $12M, 15% growth
│
├── [00:25:00] Strategic Discussion
│   ├── speaker: John Smith
│   └── mentions: Acquisition target, Company X
│
├── [00:45:00] Vote: Approve Acquisition
│   ├── type: decision
│   ├── outcome: Approved 5-1
│   └── participants: [board members]
│
└── [01:10:00] Legal Update
    ├── speaker: Bob (phone)
    └── mentions: SEC filing, deadline March 15

ARTIFACTS (from slide detection):
├── [00:08:23] Slide: "Q4 Financial Summary"
├── [00:28:45] Slide: "Acquisition Overview"
└── [00:47:12] Slide: "Vote Results"

RELATIONSHIPS DISCOVERED:
├── John Smith → CEO_OF → [Company]
├── Jane Doe → CFO_OF → [Company]
├── Bob → WORKS_AT → Legal Department
└── [Company] → CONSIDERING_ACQUISITION → Company X
```

### Audio Processing

```mermaid
flowchart TD
    AUDIO[Audio File] --> CLASSIFY{Audio Type?}
    
    CLASSIFY -->|Meeting| MEETING[Multi-Speaker Meeting]
    CLASSIFY -->|Call| CALL[Phone/Video Call]
    CLASSIFY -->|Voicemail| VM[Voicemail]
    CLASSIFY -->|Dictation| DICT[Voice Note/Dictation]
    
    subgraph MeetingProc["Meeting Processing"]
        MEETING --> M_TRANS[Transcription]
        MEETING --> M_DIAR[Diarization]
        M_TRANS --> M_ALIGN[Align to Speakers]
        M_DIAR --> M_ALIGN
        M_ALIGN --> M_TOPIC[Topic Segmentation]
        M_TOPIC --> M_ACTION[Extract Decisions/Actions]
    end
    
    subgraph CallProc["Call Processing"]
        CALL --> C_TRANS[Transcription]
        CALL --> C_DIAR[2-Party Diarization]
        C_TRANS --> C_ALIGN[Align]
        C_DIAR --> C_ALIGN
        C_ALIGN --> C_EXTRACT[Extract Key Points]
    end
    
    subgraph VMProc["Voicemail Processing"]
        VM --> VM_TRANS[Transcription]
        VM_TRANS --> VM_EXTRACT[Extract Caller/Intent]
        VM_EXTRACT --> VM_URGENT[Urgency Detection]
    end
    
    subgraph DictProc["Dictation Processing"]
        DICT --> D_TRANS[Transcription]
        D_TRANS --> D_EXTRACT[Entity Extraction]
        D_EXTRACT --> D_LINK[Link to Context]
    end
```

### Face & Voice Matching

```mermaid
flowchart TD
    subgraph FaceMatch["Face Matching Pipeline"]
        FACE_IN[Detected Face] --> FACE_EMBED[Generate Embedding]
        FACE_EMBED --> FACE_SEARCH[Search Face Index]
        FACE_SEARCH --> FACE_RESULTS[Top Candidates]
        FACE_RESULTS --> FACE_THRESH{Above Threshold?}
        FACE_THRESH -->|Yes| FACE_LINK[Link to Entity]
        FACE_THRESH -->|No| FACE_NEW[Create Unknown Face]
        FACE_THRESH -->|Uncertain| FACE_REVIEW[Queue for Review]
    end
    
    subgraph VoiceMatch["Voice Matching Pipeline"]
        VOICE_IN[Speaker Segment] --> VOICE_EMBED[Generate Embedding]
        VOICE_EMBED --> VOICE_SEARCH[Search Voice Index]
        VOICE_SEARCH --> VOICE_RESULTS[Top Candidates]
        VOICE_RESULTS --> VOICE_THRESH{Above Threshold?}
        VOICE_THRESH -->|Yes| VOICE_LINK[Link to Entity]
        VOICE_THRESH -->|No| VOICE_NEW[Create Unknown Speaker]
        VOICE_THRESH -->|Uncertain| VOICE_REVIEW[Queue for Review]
    end
    
    subgraph CrossModal["Cross-Modal Verification"]
        FACE_LINK --> VERIFY[Cross-Reference]
        VOICE_LINK --> VERIFY
        VERIFY --> BOOST[Boost Confidence if Match]
        VERIFY --> FLAG[Flag if Conflict]
    end
```

### Confidence Scoring for Media Matches

```
Face Match Confidence:
├── Cosine similarity > 0.95: Very High (auto-link)
├── Cosine similarity 0.85-0.95: High (auto-link with flag)
├── Cosine similarity 0.70-0.85: Medium (needs review)
├── Cosine similarity < 0.70: Low (likely different person)
│
├── Boosters:
│   ├── Multiple photos match: +0.1
│   ├── Name mentioned nearby: +0.15
│   ├── Expected in context: +0.1
│
└── Reducers:
    ├── Poor image quality: -0.1
    ├── Partial face: -0.15
    └── Conflicting match: -0.2

Voice Match Confidence:
├── Embedding similarity > 0.90: High
├── Embedding similarity 0.75-0.90: Medium
├── Embedding similarity < 0.75: Low
│
├── Boosters:
│   ├── Name self-identified: +0.2
│   ├── Consistent across session: +0.1
│   ├── Face match agrees: +0.15
│
└── Reducers:
    ├── Poor audio quality: -0.1
    ├── Very short segment: -0.1
    └── Multiple similar voices: -0.15

Cross-Modal Agreement:
├── Face + Voice + Name all match: Confidence = 0.99
├── Two modalities match: Confidence = 0.90
├── Single modality only: Confidence = 0.70
└── Modalities conflict: Queue for human review
```

### Media Processing Stack

| Task | Local Tools | Cloud Options |
|------|-------------|---------------|
| **OCR** | Tesseract, PaddleOCR, EasyOCR | Google Vision, AWS Textract |
| **Vision Analysis** | LLaVA, Qwen-VL, CogVLM | GPT-4V, Claude Vision, Gemini |
| **Face Detection** | InsightFace, RetinaFace, dlib | AWS Rekognition, Azure Face |
| **Face Embedding** | ArcFace, FaceNet | Cloud face APIs |
| **Transcription** | Whisper, faster-whisper | Whisper API, Deepgram, AssemblyAI |
| **Diarization** | pyannote-audio | AssemblyAI, AWS Transcribe |
| **Object Detection** | YOLOv8, DETR | Google Vision, AWS Rekognition |
| **Scene Classification** | CLIP, BLIP-2 | Cloud vision APIs |

---

## Entity Extraction & Resolution

### Extraction Pipeline

```mermaid
flowchart TD
    INPUT[Source Content] --> METHOD{Extraction Method}
    
    METHOD -->|Structured| RULE[Rule-Based Extraction]
    METHOD -->|Unstructured| NER[NER Models]
    METHOD -->|Complex| LLM[LLM Extraction]
    METHOD -->|Media| MEDIA[Media Analysis]
    
    RULE --> MERGE[Merge Results]
    NER --> MERGE
    LLM --> MERGE
    MEDIA --> MERGE
    
    MERGE --> NORMALIZE[Normalize Entities]
    NORMALIZE --> RESOLVE[Entity Resolution]
    RESOLVE --> OUTPUT[Resolved Entities]
```

### Entity Types for Investigations

| Type | Subtypes | Key Attributes |
|------|----------|----------------|
| **Person** | Individual, Suspect, Witness, Victim | Name, DOB, Identifiers, Biometrics |
| **Organization** | Company, Agency, Group, NGO | Legal name, Registration, Jurisdiction |
| **Location** | Address, Venue, Region, Country | Coordinates, Type, Jurisdiction |
| **Financial** | Account, Transaction, Asset | Numbers, Amounts, Institutions |
| **Vehicle** | Car, Boat, Aircraft | Registration, VIN, Description |
| **Device** | Phone, Computer, IP Address | Identifiers, Ownership |
| **Communication** | Email, Phone Number, Handle | Address, Associated Persons |
| **Document** | Contract, Filing, ID | Type, Reference Numbers |
| **Event** | Meeting, Call, Transaction | Time, Participants, Location |

### Entity Resolution Process

```mermaid
flowchart TD
    NEW[New Entity Mention] --> EXACT[Exact Match Check]
    
    EXACT -->|Found| LINK[Link to Existing]
    EXACT -->|Not Found| ALIAS[Alias Check]
    
    ALIAS -->|Found| LINK
    ALIAS -->|Not Found| FUZZY[Fuzzy Match]
    
    FUZZY -->|High Score| CANDIDATE[Candidate Review]
    FUZZY -->|Low Score| EMBED[Embedding Similarity]
    
    EMBED -->|Similar| CANDIDATE
    EMBED -->|Different| CREATE[Create New Entity]
    
    CANDIDATE --> CONFIDENCE{Confidence?}
    CONFIDENCE -->|High| AUTO_MERGE[Auto Merge]
    CONFIDENCE -->|Medium| QUEUE[Queue for Review]
    CONFIDENCE -->|Low| CREATE
    
    AUTO_MERGE --> UPDATE_ALIAS[Update Alias Table]
    CREATE --> UPDATE_ALIAS
    QUEUE --> HUMAN[Human Decision]
    HUMAN -->|Same| AUTO_MERGE
    HUMAN -->|Different| CREATE
```

### Cross-Modal Entity Resolution

```mermaid
flowchart TD
    subgraph Modalities["Input Modalities"]
        TEXT[Text: "John Smith"]
        EMAIL[Email: john.smith@corp.com]
        FACE[Face: embedding_xyz]
        VOICE[Voice: embedding_abc]
        PHONE[Phone: +1-555-0123]
    end

    subgraph Resolution["Resolution Engine"]
        TEXT --> NAME_MATCH[Name Matching]
        EMAIL --> EMAIL_LOOKUP[Email Lookup]
        FACE --> FACE_MATCH[Face Similarity]
        VOICE --> VOICE_MATCH[Voice Similarity]
        PHONE --> PHONE_LOOKUP[Phone Lookup]
        
        NAME_MATCH --> CANDIDATES[Candidate Pool]
        EMAIL_LOOKUP --> CANDIDATES
        FACE_MATCH --> CANDIDATES
        VOICE_MATCH --> CANDIDATES
        PHONE_LOOKUP --> CANDIDATES
        
        CANDIDATES --> SCORE[Score & Rank]
        SCORE --> DECIDE{Decision}
        
        DECIDE -->|High Confidence| LINK[Link All to Entity]
        DECIDE -->|Conflicts| REVIEW[Human Review]
        DECIDE -->|New Person| CREATE[Create Entity]
    end

    subgraph Output["Unified Entity"]
        LINK --> PERSON[Person: John Smith]
        PERSON --> ATTRS[Attributes]
        ATTRS --> A1[Names: John Smith, J. Smith]
        ATTRS --> A2[Emails: john.smith@corp.com]
        ATTRS --> A3[Phones: +1-555-0123]
        ATTRS --> A4[Face Embeddings]
        ATTRS --> A5[Voice Embeddings]
    end
```

---

## Event Modeling

### Event Taxonomy

```mermaid
mindmap
  root((Events))
    Communication
      Email Sent/Received
      Phone Call
      Meeting
      Message
      Letter
    Financial
      Payment
      Transfer
      Deposit
      Withdrawal
      Trade
    Legal
      Filing
      Judgment
      Contract Signed
      Subpoena
    Travel
      Flight
      Border Crossing
      Hotel Stay
      Vehicle Movement
    Corporate
      Incorporation
      Dissolution
      Merger
      Board Meeting
      Hiring/Firing
    Personal
      Birth
      Death
      Marriage
      Address Change
    Criminal
      Arrest
      Charge
      Conviction
      Incarceration
```

### Event Structure

```
Event:
  id: unique identifier
  type: category (communication, financial, etc.)
  subtype: specific type (email, wire_transfer, etc.)
  
  timestamp: when it occurred
  timestamp_precision: exact | day | week | month | inferred
  timestamp_end: for duration events
  
  title: brief description
  description: detailed description
  
  participants:
    - entity_id: reference
      role: sender | recipient | subject | witness | etc.
      confidence: float
  
  location:
    entity_id: reference (optional)
    address: string (optional)
    coordinates: lat/lon (optional)
  
  attributes: type-specific data
    amount: for financial
    flight_number: for travel
    case_number: for legal
    etc.
  
  evidence:
    - source_id: document or media reference
      excerpt: relevant text/timestamp
      confidence: float
  
  tags: classification tags
  confidence: overall event confidence
  embedding: vector for similarity search
```

### Event Detection

```
Detection Methods:

1. Explicit Events (high confidence)
   - Email headers → email sent/received events
   - Transaction records → financial events
   - Calendar entries → meeting events
   - Travel bookings → travel events

2. Mentioned Events (medium confidence)
   - "We met on Tuesday" → meeting event (date inferred)
   - "I'll wire the funds" → planned financial event
   - "After the trial" → legal event reference

3. Inferred Events (lower confidence)
   - Person A and B in same photo → co-location event
   - Communication pattern change → relationship change
   - Gap in records → possible concealment
```

---

## Temporal Relationships

### Time Representation

```mermaid
classDiagram
    class TemporalReference {
        +String raw_text
        +DateTime anchor_date
        +DateTime resolved_start
        +DateTime resolved_end
        +String precision
        +Float confidence
    }

    class Precision {
        <<enumeration>>
        EXACT
        MINUTE
        HOUR
        DAY
        WEEK
        MONTH
        QUARTER
        YEAR
        APPROXIMATE
        INFERRED
        UNKNOWN
    }

    TemporalReference --> Precision
```

### Temporal Precision Examples

| Raw Reference | Precision | Resolved Range |
|---------------|-----------|----------------|
| "2024-01-15 at 3:42 PM" | EXACT | Single moment |
| "January 15, 2024" | DAY | 24-hour period |
| "last Tuesday" | DAY | Computed from context |
| "last week" | WEEK | 7-day range |
| "in January" | MONTH | Month range |
| "Q4 2023" | QUARTER | 3-month range |
| "recently" | APPROXIMATE | ~30 days before doc date |
| "before the merger" | INFERRED | Before known event |
| "sometime in 2022" | YEAR | Year range |

### Temporal Relationship Types

```mermaid
flowchart LR
    E1[Event A] -->|BEFORE| E2[Event B]
    E1 -->|CAUSES| E3[Event C]
    E2 -->|CONFIRMS| E1
    E4[Event D] -->|DURING| E1
    E5[Event E] -->|IMMEDIATELY_AFTER| E1
    E6[Event F] -->|RELATED_TO| E1
```

| Relationship | Meaning | Example |
|--------------|---------|---------|
| BEFORE | A occurred before B | Payment before delivery |
| AFTER | A occurred after B | Arrest after warrant |
| DURING | A occurred during B | Call during meeting |
| CAUSES | A led to B | Complaint causes investigation |
| CONFIRMS | A verifies B occurred | Receipt confirms purchase |
| CONTRADICTS | A conflicts with B | Alibi contradicts sighting |
| IMMEDIATELY_BEFORE | A just before B | Warning before termination |
| IMMEDIATELY_AFTER | A just after B | Flight after meeting |

### Temporal Queries

```
Common temporal query patterns:

1. Point-in-time: "What was happening on March 15?"
   → Query events where timestamp range includes date

2. Period: "What happened in Q4 2023?"
   → Query events within date range

3. Sequence: "What happened after the merger?"
   → Find reference event, query events with later timestamps

4. Duration: "How long did the relationship last?"
   → Find first and last events between entities

5. Gaps: "When did communications stop?"
   → Analyze event frequency, detect anomalies

6. Patterns: "Do they meet regularly?"
   → Aggregate events, detect periodicity
```

---

## Tagging & Categorization

### Dual Classification System

```mermaid
flowchart TD
    subgraph Taxonomy["Hierarchical Categories"]
        C1[Investigation Type]
        C1 --> C2[Financial Crime]
        C1 --> C3[Corporate Intel]
        C2 --> C4[Money Laundering]
        C2 --> C5[Fraud]
        C3 --> C6[Due Diligence]
        C3 --> C7[Competitor Analysis]
    end
    
    subgraph Folksonomy["Flat Tags"]
        T1[#urgent]
        T2[#shell-company]
        T3[#offshore]
        T4[#related-party]
        T5[#whistleblower]
    end
    
    ENTITY[Entity/Event] --> C4
    ENTITY --> T2
    ENTITY --> T3
```

### Auto-Tagging Pipeline

```mermaid
flowchart TD
    CONTENT[Content] --> RULES[Rule-Based Tags]
    CONTENT --> PATTERNS[Pattern Matching]
    CONTENT --> LLM_TAG[LLM Classification]
    CONTENT --> CLUSTER[Embedding Clustering]
    
    RULES --> MERGE[Merge & Score]
    PATTERNS --> MERGE
    LLM_TAG --> MERGE
    CLUSTER --> MERGE
    
    MERGE --> THRESHOLD[Apply Thresholds]
    THRESHOLD --> MANUAL[Flag for Manual Review]
    THRESHOLD --> AUTO[Auto-Apply Tags]
```

### Investigation-Specific Tags

```yaml
# Tag categories for investigations

priority:
  - critical      # Immediate attention required
  - high          # Important, review soon
  - medium        # Standard priority
  - low           # Background/reference

status:
  - unreviewed    # Not yet examined
  - reviewed      # Examined by analyst
  - flagged       # Marked for follow-up
  - confirmed     # Verified information
  - disputed      # Conflicting information

risk_indicators:
  - shell-company
  - offshore-entity
  - pep              # Politically Exposed Person
  - sanctions-risk
  - related-party
  - unusual-pattern
  - cash-intensive
  - high-risk-jurisdiction

evidence_type:
  - direct-evidence
  - circumstantial
  - corroborating
  - contradicting
  - hearsay

source_reliability:
  - official-record
  - primary-source
  - secondary-source
  - unverified
  - anonymous
```

---

## Graph Schema

### Complete Schema Diagram

```mermaid
erDiagram
    Entity ||--o{ Participation : "participates"
    Entity ||--o{ TemporalAttribute : "has_attribute"
    Entity ||--o{ EntityTag : "tagged"
    Entity ||--o{ Alias : "known_as"
    Entity ||--o{ Identifier : "identified_by"
    Entity ||--o{ FaceEmbedding : "has_face"
    Entity ||--o{ VoiceEmbedding : "has_voice"
    
    Event ||--o{ Participation : "involves"
    Event ||--o{ EventTag : "tagged"
    Event ||--o{ EventChain : "linked"
    Event ||--o{ Evidence : "supported_by"
    
    Document ||--o{ Chunk : "contains"
    Document ||--o{ Evidence : "provides"
    
    MediaAsset ||--o{ Evidence : "provides"
    MediaAsset ||--o{ DetectedFace : "contains"
    MediaAsset ||--o{ SpeakerSegment : "contains"
    
    Tag ||--o{ EntityTag : "applied"
    Tag ||--o{ EventTag : "applied"
    
    Category ||--o{ Category : "parent"

    Entity {
        string id PK
        string canonical_name
        string type
        datetime first_seen
        datetime last_seen
        float confidence
        vector embedding
    }

    Event {
        string id PK
        datetime timestamp
        string precision
        string type
        string subtype
        string title
        text description
        float confidence
        vector embedding
    }

    Participation {
        string role
        float confidence
        json attributes
    }

    Evidence {
        string source_type
        string source_id
        string excerpt
        json location
        float confidence
    }

    Document {
        string id PK
        string path
        string content_hash
        string doc_type
        datetime created
        datetime ingested
    }

    MediaAsset {
        string id PK
        string type
        string path
        int duration
        datetime captured
        json metadata
    }
```

### Relationship Types

```
Entity-to-Entity Relationships:
├── WORKS_FOR (person → organization)
├── OWNS (entity → asset)
├── CONTROLS (person → organization)
├── RELATED_TO (person → person, family/associate)
├── COMMUNICATES_WITH (entity → entity)
├── TRANSACTS_WITH (entity → entity)
├── LOCATED_AT (entity → location)
├── MEMBER_OF (person → organization)
├── OFFICER_OF (person → organization, with role)
├── SHAREHOLDER_OF (entity → organization, with percentage)
└── REPRESENTS (person → entity, legal representation)

Event-to-Event Relationships:
├── CAUSED_BY
├── LEADS_TO
├── CONFIRMS
├── CONTRADICTS
├── PART_OF (sub-event)
├── FOLLOWS
└── CONCURRENT_WITH

Entity-to-Event Relationships:
├── PARTICIPATED_IN (with role)
├── MENTIONED_IN
├── SUBJECT_OF
└── WITNESS_TO
```

---

## Graph Updates & Maintenance

### Update Architecture

```mermaid
flowchart TD
    subgraph Sources["Update Sources"]
        NEW_DOC[New Document]
        MOD_DOC[Modified Document]
        DEL_DOC[Deleted Document]
        MANUAL[Manual Correction]
        EXTERNAL[External Feed]
    end

    subgraph Detection["Change Detection"]
        WATCH[File Watcher]
        WEBHOOK[Webhook Receiver]
        API[API Input]
        HASH[Content Hashing]
        DIFF[Diff Computation]
    end

    subgraph Processing["Update Processing"]
        QUEUE[Job Queue]
        EXTRACT[Delta Extraction]
        RESOLVE[Entity Resolution]
        CONFLICT[Conflict Resolution]
    end

    subgraph Apply["Apply Changes"]
        INSERT[Insert New]
        UPDATE[Update Existing]
        DEPRECATE[Deprecate Old]
        REINDEX[Update Indexes]
    end

    subgraph Audit["Audit Trail"]
        LOG[Change Log]
        NOTIFY[Notifications]
        ROLLBACK[Rollback Support]
    end

    Sources --> Detection
    Detection --> Processing
    Processing --> Apply
    Apply --> Audit
```

### Change Detection Strategy

```
For each incoming document:

1. Compute content hash
2. Lookup existing hash in database

If hash matches:
    → Skip processing (no changes)

If hash differs and document exists:
    → Compute diff at chunk level
    → Re-extract only changed chunks
    → Merge with existing graph data
    → Preserve unchanged relationships
    → Log changes for audit

If document is new:
    → Full extraction pipeline
    → Entity resolution against existing
    → Insert with evidence links

If document deleted:
    → Remove direct evidence links
    → Mark entities as "evidence_reduced"
    → Do NOT delete entities (may have other evidence)
    → Log deletion for audit
```

### Update Scenarios

```mermaid
flowchart TD
    subgraph Scenarios["Update Scenarios"]
        S1[New Information]
        S2[Correction]
        S3[Contradiction]
        S4[Time Update]
        S5[Merge Required]
        S6[Split Required]
    end

    S1 --> ADD[Add to Graph]
    S2 --> SUPERSEDE[Mark Old as Superseded]
    S3 --> BOTH[Keep Both + Flag Conflict]
    S4 --> TEMPORAL[Update Temporal Bounds]
    S5 --> MERGE_OP[Merge Entities]
    S6 --> SPLIT_OP[Split Entity]

    ADD --> LOG[Audit Log]
    SUPERSEDE --> LOG
    BOTH --> LOG
    TEMPORAL --> LOG
    MERGE_OP --> LOG
    SPLIT_OP --> LOG
```

### Conflict Resolution

```
Conflict Types and Resolutions:

1. Attribute Conflict (same entity, different values)
   Example: Two documents show different addresses
   Resolution:
   ├── If timestamps differ → Use most recent
   ├── If confidence differs → Use highest confidence
   ├── If both valid → Store both with time bounds
   └── If unclear → Flag for human review

2. Entity Ambiguity (unclear if same entity)
   Example: "John Smith" - same person or different?
   Resolution:
   ├── High similarity + corroborating evidence → Auto-merge
   ├── Some similarity + no conflicts → Queue for review
   ├── Low similarity or conflicts → Keep separate
   └── After human decision → Update alias table

3. Event Contradiction (conflicting accounts)
   Example: Document A says meeting was Monday, B says Tuesday
   Resolution:
   ├── Keep both versions linked
   ├── Flag as conflicting
   ├── Compute confidence based on source reliability
   └── Present both to analyst with evidence

4. Temporal Conflict (impossible timeline)
   Example: Event B references Event A, but B dated before A
   Resolution:
   ├── Flag timeline inconsistency
   ├── Check for date parsing errors
   ├── Mark lower-confidence event as "disputed"
   └── Queue for human review
```

### Entity Merge/Split Operations

```
Entity Merge:
  Trigger: Determination that two entities are same person/org
  
  Process:
  1. Select primary entity (usually older or more complete)
  2. Copy aliases from secondary to primary
  3. Copy unique identifiers from secondary
  4. Redirect all relationships to primary
  5. Redirect all event participations to primary
  6. Merge face/voice embeddings
  7. Mark secondary as "merged_into" primary
  8. Do NOT delete secondary (audit trail)
  9. Log merge with justification

Entity Split:
  Trigger: Discovery that one entity represents multiple real entities
  
  Process:
  1. Create new entity for split-off portion
  2. Analyst assigns relationships to correct entity
  3. Analyst assigns event participations
  4. Split identifiers appropriately
  5. Update alias tables
  6. Log split with justification
  7. Flag related items for review
```

### Change Log Schema

```
ChangeLog Entry:
  id: unique identifier
  timestamp: when change occurred
  
  change_type: 
    - entity_created
    - entity_updated
    - entity_merged
    - entity_split
    - entity_deprecated
    - event_created
    - event_updated
    - relationship_created
    - relationship_removed
    - evidence_added
    - evidence_removed
  
  target_type: entity | event | relationship
  target_id: affected item
  
  before_state: JSON snapshot (for updates)
  after_state: JSON snapshot
  
  triggered_by:
    - system_ingestion
    - manual_edit
    - merge_operation
    - external_feed
  
  source_document: triggering document (if applicable)
  user_id: analyst who made change (if manual)
  justification: reason for change (if manual)
  
  reversible: boolean
  reversed: boolean
  reversed_by: reference to reversal entry
```

### Maintenance Operations

```
Scheduled Maintenance:

Daily:
├── Process queued documents
├── Update search indexes
├── Compute entity confidence scores
└── Generate change summary

Weekly:
├── Orphan detection (entities with no evidence)
├── Stale entity review (no recent activity)
├── Duplicate detection scan
└── Relationship inference run

Monthly:
├── Full reindex of vector store
├── Archive old change logs
├── Generate investigation summaries
└── Review flagged conflicts

On-Demand:
├── Bulk re-extraction (schema change)
├── Entity cleanup
├── Graph consistency check
└── Backup and recovery
```

---

## Query Intelligence

### Query Understanding Flow

```mermaid
flowchart TD
    QUESTION[User Question] --> CLASSIFY[Classify Intent]
    CLASSIFY --> EXTRACT[Extract Parameters]
    EXTRACT --> PLAN[Plan Queries]
    PLAN --> EXECUTE[Execute Queries]
    EXECUTE --> EVALUATE{Sufficient Data?}
    EVALUATE -->|No| EXPAND[Expand Search]
    EXPAND --> EXECUTE
    EVALUATE -->|Yes| GENERATE[Generate Answer]
    GENERATE --> CITE[Add Citations]
    CITE --> RESPONSE[Response to User]
```

### Intent Classification

```
Query Intent Types:

1. Entity Lookup
   "Who is John Smith?"
   "Tell me about Acme Corp"
   "What do we know about 123 Main St?"
   → Query entity profile, attributes, relationships, events

2. Event Query
   "What happened on January 15?"
   "Show me all wire transfers over $10,000"
   "When did they last communicate?"
   → Query events with filters

3. Relationship Query
   "How are John and Jane connected?"
   "Who does Acme Corp do business with?"
   "What's the ownership structure?"
   → Query paths and relationships between entities

4. Timeline Query
   "Show me the timeline for this case"
   "What's the sequence of events?"
   "History of communications between A and B"
   → Query events, sort chronologically, build narrative

5. Pattern Query
   "Are there any unusual transactions?"
   "Who else uses this address?"
   "Find similar patterns to Case X"
   → Aggregate queries, anomaly detection

6. Aggregate Query
   "How many transactions total?"
   "What's the total amount transferred?"
   "How often do they meet?"
   → Counting, summing, statistics
```

### Query Planning

```mermaid
flowchart TD
    PARAMS[Extracted Parameters] --> HAS_ENTITY{Has Entities?}
    
    HAS_ENTITY -->|Yes| RESOLVE_ENT[Resolve Entity IDs]
    HAS_ENTITY -->|No| HAS_TIME{Has Time Filter?}
    
    RESOLVE_ENT --> FOUND{Found?}
    FOUND -->|Yes| ADD_ENT[Add Entity Queries]
    FOUND -->|No| FUZZY[Fuzzy/Vector Search]
    
    ADD_ENT --> HAS_TIME
    FUZZY --> HAS_TIME
    
    HAS_TIME -->|Yes| ADD_TIME[Add Time Filter]
    HAS_TIME -->|No| HAS_TYPE{Has Event Type?}
    
    ADD_TIME --> HAS_TYPE
    
    HAS_TYPE -->|Yes| ADD_TYPE[Add Type Filter]
    HAS_TYPE -->|No| RELATIONSHIP{Relationship Query?}
    
    ADD_TYPE --> RELATIONSHIP
    
    RELATIONSHIP -->|Yes, 2+ entities| ADD_PATH[Add Path Queries]
    RELATIONSHIP -->|Yes, 1 entity| ADD_RELS[Add Relationship Queries]
    RELATIONSHIP -->|No| SEMANTIC{Need Semantic?}
    
    ADD_PATH --> SEMANTIC
    ADD_RELS --> SEMANTIC
    
    SEMANTIC -->|Yes| ADD_VECTOR[Add Vector Search]
    SEMANTIC -->|No| FINALIZE[Finalize Plan]
    
    ADD_VECTOR --> FINALIZE
```

### Query Execution Strategy

```
Query Plan Structure:

1. Primary Queries (execute first)
   - Entity lookups by ID
   - Direct relationship queries
   - Exact time range queries

2. Secondary Queries (expand context)
   - Related entities
   - Associated events
   - Supporting evidence

3. Tertiary Queries (fill gaps)
   - Vector similarity search
   - Fuzzy matching
   - Inferred relationships

Execution Rules:
- Run same-priority queries in parallel
- Stop early if sufficient data found
- Apply fallback queries if primary returns empty
- Cache intermediate results
- Track query sources for citation
```

### Answer Generation

```
Answer Generation Process:

1. Collect Query Results
   - Merge results from multiple queries
   - Deduplicate entities and events
   - Rank by relevance to question

2. Build Context
   - Organize chronologically
   - Group by entity or topic
   - Identify key facts

3. Generate Response
   - Use LLM with structured context
   - Answer the specific question asked
   - Include relevant details
   - Note confidence levels

4. Add Citations
   - Link each claim to source
   - Include document references
   - Note conflicting information

5. Suggest Follow-ups
   - Related questions to explore
   - Gaps in available information
   - Additional searches to run
```

### Example Query Processing

```
Question: "What is the relationship between John Smith and Acme Corp?"

Step 1: Classify Intent
→ relationship_query (two entities)

Step 2: Extract Parameters
→ entities: ["John Smith", "Acme Corp"]
→ relationship_types: any
→ time: none specified

Step 3: Resolve Entities
→ "John Smith" → entity_person_042 (confidence: 0.95)
→ "Acme Corp" → entity_org_017 (confidence: 0.98)

Step 4: Plan Queries
Query 1: Direct relationships between entities
Query 2: Co-participation in events
Query 3: Indirect paths (up to 3 hops)
Query 4: Semantic search for context

Step 5: Execute Queries
Query 1 Results:
  - OFFICER_OF (role: CEO, since: 2019-01-15)
  - SHAREHOLDER_OF (percentage: 45%, since: 2015-06-01)

Query 2 Results:
  - 47 shared events (board meetings, filings, etc.)

Query 3 Results:
  - Also connected via Acme Holdings (parent company)

Query 4 Results:
  - News article: "Smith founded Acme in 2010"
  - SEC filing: Annual report mentions Smith as founder

Step 6: Generate Answer
"John Smith has multiple relationships with Acme Corp:

**Direct Relationships:**
- CEO since January 2019 [source: corporate_filing_2019]
- 45% shareholder since June 2015 [source: stock_records]
- Founder in 2010 [source: news_article_xyz]

**Involvement:**
- Participated in 47 recorded events (board meetings, SEC filings)
- Connected to parent company Acme Holdings

**Timeline:**
- 2010: Founded Acme Corp
- 2015: Acquired 45% ownership stake
- 2019: Appointed CEO

Would you like to see the detailed timeline or explore other relationships?"
```

---

## Timeline Visualization

### Timeline Data Structure

```
Timeline:
  time_slices: array of time periods
  entities: entities appearing in timeline
  events: events in chronological order
  edges: connections between events
  
TimeSlice:
  start: datetime
  end: datetime  
  label: display string ("Jan 2024", "Week 3", etc.)
  precision: granularity level
  event_ids: events in this slice
  
TimelineEvent:
  id: event reference
  timestamp: when
  precision: how exact
  type: event category
  title: brief description
  participants: who was involved
  tags: classifications
  importance: display priority
  
TimelineEdge:
  source_id: from event
  target_id: to event
  relationship: how connected
  style: visual style hint
```

### Timeline View Types

```mermaid
flowchart LR
    subgraph Chronological["Chronological View"]
        direction TB
        T1[Jan 1] --> E1[Event A]
        T2[Jan 5] --> E2[Event B]
        T3[Jan 12] --> E3[Event C]
    end
    
    subgraph EntityLanes["Entity Lanes View"]
        direction TB
        L1[Person A ----●----●--------]
        L2[Person B --------●----●----]
        L3[Org X    ----●--------●----]
    end
    
    subgraph Network["Network View"]
        N1((Event A)) --- N2((Event B))
        N2 --- N3((Event C))
        N1 --- N3
    end
```

### Timeline Mermaid Example

```mermaid
timeline
    title Investigation Timeline: Case 2024-001
    
    section Q1 2024
        January 15 : Wire transfer $500K : John Smith → Offshore Account
        January 22 : Shell company incorporated : Cayman Islands
        February 3 : Property purchase : 123 Palm Beach Drive
        March 10 : SEC inquiry initiated : Insider trading concerns
    
    section Q2 2024  
        April 5 : Subpoena issued : Financial records requested
        April 20 : Bank records received : Multiple suspicious transactions
        May 15 : Witness interview : Former employee testimony
        June 1 : Arrest warrant issued : Securities fraud charges
```

---

## Unified Graph-Timeline View

### Combined Visualization

```mermaid
flowchart TB
    subgraph Time_2024_01["January 2024"]
        direction LR
        JS1[👤 John Smith]
        WT1[💰 Wire Transfer<br/>$500K]
        OFF1[🏦 Offshore Account]
        
        JS1 -->|sender| WT1
        WT1 -->|recipient| OFF1
    end

    subgraph Time_2024_01_22["January 22, 2024"]
        direction LR
        SHELL[🏢 Shell Corp Inc]
        JS2[👤 John Smith]
        
        JS2 -->|incorporates| SHELL
        SHELL -->|jurisdiction| CAYMAN[📍 Cayman Islands]
    end

    subgraph Time_2024_02["February 2024"]
        direction LR
        PROP[🏠 Property Purchase]
        JS3[👤 John Smith]
        ADDR[📍 123 Palm Beach]
        
        JS3 -->|buyer| PROP
        PROP -->|property| ADDR
    end

    WT1 -.->|funds used for| PROP
    SHELL -.->|intermediary| WT1
```

### Entity Relationship Network

```mermaid
graph TD
    subgraph People["People"]
        JS[👤 John Smith<br/>CEO, Suspect]
        JD[👤 Jane Doe<br/>CFO]
        BW[👤 Bob Wilson<br/>Attorney]
    end

    subgraph Organizations["Organizations"]
        ACME[🏢 Acme Corp]
        SHELL[🏢 Shell Corp Inc]
        OFFSHORE[🏦 Offshore Bank]
    end

    subgraph Assets["Assets"]
        PROP[🏠 Palm Beach Property]
        ACCT[💳 Account ***4521]
    end

    JS -->|CEO of| ACME
    JS -->|controls| SHELL
    JS -->|owns| PROP
    JD -->|CFO of| ACME
    BW -->|represents| JS
    
    SHELL -->|account at| OFFSHORE
    ACME -->|transfers to| SHELL
    SHELL -->|purchases| PROP
    
    ACCT -->|held at| OFFSHORE

    style JS fill:#ffcccc
    style SHELL fill:#ffffcc
    style OFFSHORE fill:#ffffcc
```

---

## Domain Configurations

### Financial Investigation Domain

```yaml
domain: financial_investigation

entity_types:
  person:
    subtypes: [suspect, witness, victim, associate]
    key_attributes:
      - full_name
      - date_of_birth
      - ssn_last4
      - known_addresses
      - known_employers
    risk_indicators:
      - pep_status
      - sanctions_match
      - adverse_media

  organization:
    subtypes: [corporation, llc, trust, shell_company]
    key_attributes:
      - legal_name
      - registration_number
      - jurisdiction
      - registered_agent
      - incorporation_date
      - status
    risk_indicators:
      - shell_company_indicators
      - high_risk_jurisdiction
      - nominee_directors

  financial_account:
    subtypes: [bank_account, brokerage, crypto_wallet]
    key_attributes:
      - account_number_masked
      - institution
      - account_type
      - currency
    
  transaction:
    subtypes: [wire, ach, check, cash, crypto]
    key_attributes:
      - amount
      - currency
      - date
      - reference
      - originator
      - beneficiary

event_types:
  wire_transfer:
    participants: [sender, recipient, intermediary]
    required_fields: [amount, currency, date]
    
  account_opening:
    participants: [account_holder, institution]
    required_fields: [date, account_type]
    
  incorporation:
    participants: [incorporator, registered_agent]
    required_fields: [date, jurisdiction, entity_name]
    
  property_transaction:
    participants: [buyer, seller, agent]
    required_fields: [date, property, amount]

relationship_types:
  beneficial_owner:
    source: person
    target: organization
    attributes: [percentage, since, through]
    
  nominee_for:
    source: person
    target: person
    attributes: [capacity, since]
    
  transacts_with:
    source: entity
    target: entity
    attributes: [volume, frequency, total_amount]
```

### Corporate Intelligence Domain

```yaml
domain: corporate_intelligence

entity_types:
  company:
    subtypes: [public, private, subsidiary, joint_venture]
    key_attributes:
      - legal_name
      - ticker
      - industry
      - headquarters
      - employee_count
      - revenue
      
  executive:
    subtypes: [ceo, cfo, director, founder]
    key_attributes:
      - name
      - title
      - tenure
      - compensation
      - prior_roles
      
  product:
    key_attributes:
      - name
      - category
      - launch_date
      - status
      
  patent:
    key_attributes:
      - patent_number
      - title
      - filing_date
      - status
      - inventors

event_types:
  acquisition:
    participants: [acquirer, target, advisors]
    required_fields: [date, amount, status]
    
  funding_round:
    participants: [company, investors, lead_investor]
    required_fields: [date, amount, series, valuation]
    
  executive_change:
    participants: [person, company]
    required_fields: [date, old_role, new_role, reason]
    
  product_launch:
    participants: [company, product]
    required_fields: [date, market]

relationship_types:
  subsidiary_of:
    source: company
    target: company
    attributes: [percentage, since]
    
  competes_with:
    source: company
    target: company
    attributes: [markets, intensity]
    
  supplies_to:
    source: company
    target: company
    attributes: [products, volume]
```

### Legal/Litigation Domain

```yaml
domain: legal_investigation

entity_types:
  case:
    key_attributes:
      - case_number
      - court
      - filing_date
      - case_type
      - status
      
  party:
    subtypes: [plaintiff, defendant, witness, expert]
    key_attributes:
      - name
      - role
      - representation
      
  attorney:
    key_attributes:
      - name
      - bar_number
      - firm
      
  document:
    subtypes: [complaint, motion, order, deposition, exhibit]
    key_attributes:
      - title
      - filing_date
      - docket_number

event_types:
  filing:
    participants: [filer, court]
    required_fields: [date, document_type, docket_number]
    
  hearing:
    participants: [judge, parties, attorneys]
    required_fields: [date, type, outcome]
    
  deposition:
    participants: [deponent, examining_attorney, defending_attorney]
    required_fields: [date, location, topics]
    
  ruling:
    participants: [judge, parties]
    required_fields: [date, motion, outcome]
```

---

## Local Deployment

### System Requirements

| Component | Minimum | Recommended |
|-----------|---------|-------------|
| CPU | 8 cores | 16+ cores |
| RAM | 32 GB | 64+ GB |
| Storage | 500 GB SSD | 2+ TB NVMe |
| GPU | - | Apple Silicon or NVIDIA (for local LLM) |

### Architecture Diagram

```mermaid
flowchart TB
    subgraph Host["Host Machine (Mac Studio / Linux Server)"]
        subgraph Docker["Docker Containers"]
            NEO4J[(Neo4j)]
            QDRANT[(Qdrant)]
            REDIS[(Redis)]
            MINIO[(MinIO)]
            API[API Server]
        end
        
        subgraph Native["Native Processes"]
            OLLAMA[Ollama LLM]
            WHISPER[Whisper]
            FFMPEG[FFmpeg]
        end
        
        subgraph Volumes["Data Volumes"]
            GRAPH_DATA[Graph Data]
            VECTOR_DATA[Vector Data]
            MEDIA_DATA[Media Storage]
            DOCS[Documents]
        end
    end
    
    UI[Web Interface] --> API
    API --> NEO4J
    API --> QDRANT
    API --> REDIS
    API --> MINIO
    API --> OLLAMA
    API --> WHISPER
    
    NEO4J --> GRAPH_DATA
    QDRANT --> VECTOR_DATA
    MINIO --> MEDIA_DATA
```

### Docker Compose

```yaml
version: '3.8'

services:
  neo4j:
    image: neo4j:5.15-community
    container_name: investigator-neo4j
    ports:
      - "7474:7474"
      - "7687:7687"
    volumes:
      - ./data/neo4j:/data
      - ./data/neo4j/logs:/logs
    environment:
      - NEO4J_AUTH=neo4j/investigator2024
      - NEO4J_PLUGINS=["apoc", "graph-data-science"]
      - NEO4J_dbms_memory_pagecache_size=4G
      - NEO4J_dbms_memory_heap_max__size=4G
    healthcheck:
      test: ["CMD", "curl", "-f", "http://localhost:7474"]
      interval: 10s
      timeout: 5s
      retries: 5

  qdrant:
    image: qdrant/qdrant:latest
    container_name: investigator-qdrant
    ports:
      - "6333:6333"
    volumes:
      - ./data/qdrant:/qdrant/storage

  redis:
    image: redis:7-alpine
    container_name: investigator-redis
    ports:
      - "6379:6379"
    volumes:
      - ./data/redis:/data
    command: redis-server --appendonly yes

  minio:
    image: minio/minio
    container_name: investigator-minio
    ports:
      - "9000:9000"
      - "9001:9001"
    volumes:
      - ./data/minio:/data
    environment:
      - MINIO_ROOT_USER=investigator
      - MINIO_ROOT_PASSWORD=investigator2024
    command: server /data --console-address ":9001"

  api:
    build: ./api
    container_name: investigator-api
    ports:
      - "8000:8000"
    volumes:
      - ./documents:/app/documents
      - ./config:/app/config
    environment:
      - NEO4J_URI=bolt://neo4j:7687
      - NEO4J_USER=neo4j
      - NEO4J_PASSWORD=investigator2024
      - QDRANT_HOST=qdrant
      - REDIS_HOST=redis
      - MINIO_HOST=minio
      - OLLAMA_HOST=host.docker.internal
    depends_on:
      neo4j:
        condition: service_healthy

networks:
  default:
    name: investigator-network
```

### Local LLM Setup

```bash
# Install Ollama (Mac/Linux)
curl -fsSL https://ollama.com/install.sh | sh

# Pull required models
ollama pull llama3.1:8b          # General extraction
ollama pull llama3.1:70b-q4      # Complex reasoning (if RAM allows)
ollama pull nomic-embed-text     # Text embeddings
ollama pull llava:13b            # Vision analysis

# For transcription
pip install faster-whisper
# Or use OpenAI Whisper
pip install openai-whisper

# For speaker diarization  
pip install pyannote.audio

# For face detection
pip install insightface onnxruntime
```

### Project Structure

```
investigator/
├── docker-compose.yml
├── .env
│
├── api/
│   ├── Dockerfile
│   ├── requirements.txt
│   ├── main.py
│   └── src/
│       ├── ingestion/
│       ├── processing/
│       ├── extraction/
│       ├── resolution/
│       ├── storage/
│       ├── query/
│       ├── media/
│       └── llm/
│
├── config/
│   ├── domains/
│   │   ├── financial.yaml
│   │   ├── corporate.yaml
│   │   └── legal.yaml
│   ├── taxonomy.yaml
│   ├── tag_rules.yaml
│   └── entity_types.yaml
│
├── data/
│   ├── neo4j/
│   ├── qdrant/
│   ├── redis/
│   └── minio/
│
├── documents/           # Input documents
│   ├── inbox/          # Auto-ingest folder
│   └── processed/      # Processed originals
│
├── ui/                  # Web interface
│   ├── package.json
│   └── src/
│
└── scripts/
    ├── setup.sh
    ├── ingest.py
    └── query.py
```

### Resource Estimates

For Mac Studio M2 Ultra with 64GB RAM:

| Component | RAM Usage | Storage |
|-----------|-----------|---------|
| Neo4j | 8 GB | Variable |
| Qdrant | 4 GB | ~1GB per 1M vectors |
| Redis | 1 GB | Variable |
| Ollama (llama3.1:8b) | 6 GB | 5 GB |
| Ollama (llama3.1:70b-q4) | 42 GB | 40 GB |
| Ollama (llava:13b) | 10 GB | 8 GB |
| Whisper (large-v3) | 4 GB | 3 GB |
| pyannote | 2 GB | 1 GB |
| API Server | 2 GB | - |

Can run comfortably with 8B models + all services. Use 70B model for complex analysis on demand.

---

## API Reference

### Document Ingestion

```
POST /api/v1/documents/ingest

Request:
  Content-Type: multipart/form-data
  - file: document file
  - metadata: JSON object (optional)
    - source: origin of document
    - classification: security level
    - tags: initial tags

Response:
  {
    "status": "processed",
    "doc_id": "doc_abc123",
    "entities_found": 12,
    "events_found": 5,
    "processing_time_ms": 2340
  }
```

### Entity Query

```
GET /api/v1/entities/{entity_id}

Response:
  {
    "id": "entity_042",
    "canonical_name": "John Smith",
    "type": "person",
    "aliases": ["J. Smith", "Johnny Smith"],
    "attributes": [
      {"key": "dob", "value": "1975-03-15"},
      {"key": "employer", "value": "Acme Corp", "since": "2019-01-15"}
    ],
    "relationships": [...],
    "recent_events": [...],
    "confidence": 0.95
  }
```

### Relationship Query

```
POST /api/v1/relationships/find

Request:
  {
    "entity_a": "entity_042",
    "entity_b": "entity_017",
    "max_depth": 3,
    "time_range": {
      "start": "2020-01-01",
      "end": "2024-12-31"
    }
  }

Response:
  {
    "direct_relationships": [...],
    "indirect_paths": [...],
    "shared_events": [...],
    "strength_score": 0.85
  }
```

### Natural Language Query

```
POST /api/v1/query

Request:
  {
    "question": "What is the relationship between John Smith and Acme Corp?",
    "context": {
      "case_id": "case_2024_001",
      "time_range": {...}
    }
  }

Response:
  {
    "answer": "John Smith has multiple relationships with Acme Corp...",
    "confidence": 0.92,
    "sources": [
      {"doc_id": "doc_123", "excerpt": "..."},
      {"doc_id": "doc_456", "excerpt": "..."}
    ],
    "entities_referenced": ["entity_042", "entity_017"],
    "follow_up_suggestions": [
      "When did John Smith join Acme Corp?",
      "What other companies is John Smith affiliated with?"
    ]
  }
```

### Timeline Query

```
GET /api/v1/timeline

Parameters:
  - entities: comma-separated entity IDs (optional)
  - start: ISO date
  - end: ISO date
  - event_types: filter by types (optional)
  - tags: filter by tags (optional)
  - limit: max events (default 100)

Response:
  {
    "time_slices": [
      {
        "period": "2024-01",
        "events": [...]
      }
    ],
    "total_events": 47,
    "entities_involved": [...]
  }
```

---

## Appendices

### Appendix A: Extraction Prompts

#### Entity Extraction

```
Analyze this text and extract all entities relevant to an investigation.

For each entity provide:
- name: As mentioned in text
- type: person | organization | location | financial_account | asset | document
- aliases: Other names or references
- attributes: Key details (dates, amounts, identifiers)
- confidence: How certain (0-1)

Focus on:
- People (names, titles, roles)
- Organizations (companies, agencies, groups)
- Locations (addresses, cities, countries)
- Financial (accounts, amounts, transactions)
- Identifiers (SSN, EIN, account numbers - masked)

Text:
{content}

Return as JSON array.
```

#### Event Extraction

```
Extract events from this text that would be relevant to an investigation.

For each event:
- type: communication | financial | legal | travel | corporate | personal
- subtype: specific category
- timestamp: when (exact or approximate)
- title: brief description
- participants: who was involved and their roles
- details: key facts (amounts, locations, outcomes)
- confidence: certainty level

Text:
{content}

Document date: {doc_date}
Document type: {doc_type}

Return as JSON array.
```

#### Relationship Extraction

```
Identify relationships between entities in this text.

For each relationship:
- source: entity name
- target: entity name
- type: ownership | employment | family | business | financial | legal
- attributes: details (percentage, role, since/until)
- evidence: supporting quote from text

Text:
{content}

Known entities: {entity_list}

Return as JSON array.
```

### Appendix B: Graph Queries

#### Entity Profile Query

```cypher
MATCH (e:Entity {id: $entity_id})
OPTIONAL MATCH (e)-[attr:HAS_ATTRIBUTE]->(a)
OPTIONAL MATCH (e)-[r]-(related:Entity)
WHERE type(r) <> 'PARTICIPATED_IN'
OPTIONAL MATCH (e)-[:PARTICIPATED_IN]->(ev:Event)
RETURN e,
       collect(DISTINCT {key: a.key, value: a.value, since: attr.valid_from}) as attributes,
       collect(DISTINCT {type: type(r), entity: related, direction: CASE WHEN startNode(r) = e THEN 'outgoing' ELSE 'incoming' END}) as relationships,
       collect(DISTINCT ev) as events
```

#### Relationship Path Query

```cypher
MATCH (a:Entity {id: $entity_a}), (b:Entity {id: $entity_b})
MATCH path = shortestPath((a)-[*1..4]-(b))
WHERE ALL(r IN relationships(path) WHERE type(r) <> 'PARTICIPATED_IN')
RETURN [n IN nodes(path) | {id: n.id, name: n.canonical_name, type: n.type}] as nodes,
       [r IN relationships(path) | type(r)] as relationships
LIMIT 10
```

#### Timeline Query

```cypher
MATCH (ev:Event)
WHERE ev.timestamp >= datetime($start) AND ev.timestamp <= datetime($end)
OPTIONAL MATCH (ev)<-[p:PARTICIPATED_IN]-(e:Entity)
OPTIONAL MATCH (ev)-[:EVIDENCED_BY]->(d:Document)
RETURN ev,
       collect(DISTINCT {entity: e, role: p.role}) as participants,
       collect(DISTINCT d.id) as sources
ORDER BY ev.timestamp
LIMIT $limit
```

### Appendix C: Security Considerations

```
Data Protection:
- All PII encrypted at rest
- Role-based access control
- Audit logging of all queries
- Data retention policies enforced

Access Levels:
- Viewer: Read-only access to assigned cases
- Analyst: Full read, add annotations
- Investigator: Full read/write, create cases
- Admin: System configuration, user management

Audit Requirements:
- Log all document ingestion
- Log all queries with user ID
- Log all entity/event modifications
- Retain logs per compliance requirements
```

---

## Document Information

**Version:** 2.0  
**Last Updated:** 2024  
**Classification:** Internal Use  

**Changelog:**
- v2.0: Added multimedia processing, graph updates, query intelligence
- v1.0: Initial document with core architecture
