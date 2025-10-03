name: "Pickleball AI Video Analysis System - Product Requirements Document"
description: |
  Comprehensive PRD for an AI-powered pickleball game analysis system that detects shots, tracks players, generates statistics, and produces annotated videos with performance insights.

---

# Executive Summary

## Problem Statement

Pickleball players at all skill levels struggle to objectively assess their performance during games. Current solutions require:
- **Manual video review**: Time-consuming frame-by-frame analysis
- **Subjective assessment**: Relying on memory and biased self-evaluation
- **Expensive coaching**: Professional analysis is cost-prohibitive for recreational players
- **No quantitative data**: Lack of statistics to track improvement over time

**The core problem**: Players can't efficiently identify their strengths and weaknesses to improve their game.

## Solution Overview

An **AI-powered video analysis system** that automatically:
1. **Detects and tracks** all 4 players (doubles) or 2 players (singles) throughout the game
2. **Identifies shot types** (dinks, drives, volleys, serves, errors)
3. **Calculates statistics** (shot speeds, counts, rally length, court positioning)
4. **Generates annotated videos** with bounding boxes, labels, and real-time stats overlay
5. **Creates PDF reports** with charts, player comparisons, and DUPR-based matchup analysis
6. **Publishes to YouTube** for easy sharing and portfolio building

**Unique Value**: Combines computer vision (YOLO + ResNet50) with pickleball-specific shot classification to deliver professional-grade analysis at consumer scale.

## Success Metrics

**MVP Success Criteria (1 Month)**:
- ✅ Process 10 full game videos end-to-end
- ✅ Achieve >85% accuracy on shot detection (dink, drive, volley, serve)
- ✅ Generate annotated video + PDF report within 2 hours (batch processing)
- ✅ Player tracking maintains ID consistency across >90% of rallies
- ✅ Successfully upload 10 analyzed videos to YouTube

**Business Metrics (3-6 Months)**:
- 100 videos analyzed
- 50 unique players using the system
- 80% user satisfaction (would recommend to others)
- Foundation for monetization (premium features defined)

---

# User Personas & Scenarios

## Primary User Persona

**Name**: Alex - Competitive Recreational Player
**DUPR Rating**: 3.5-4.0
**Goals**:
- Understand why they lose points (unforced errors vs opponent winners)
- Identify skill gaps (e.g., weak backhand dinks, poor kitchen positioning)
- Track improvement over time
- Share highlights with friends/coaches

**Pain Points**:
- Can't remember specific rally mistakes after the game
- Don't know if their drives are too high or too slow
- Want data-driven insights without paying $100/hour for coaching

## Secondary User Personas

**Coach Carlos**:
- Analyzes multiple students' games
- Needs side-by-side player comparisons
- Wants to assign targeted drills based on weaknesses

**Club Manager Lisa**:
- Runs tournaments and leagues
- Needs performance analytics for seeding/rankings
- Wants engaging content for club marketing (YouTube highlights)

---

# User Stories & Flows

## Epic 1: Game Video Analysis

### Story 1.1: Upload and Process Game Video

**As a player**, I want to upload my game video and receive automated analysis so that I can understand my performance without manual review.

**User Flow**:
```mermaid
graph TB
    A[User places video in input folder] --> B{Video found?}
    B -->|Yes| C[System detects video automatically]
    B -->|No| D[User manually selects video from folder]
    C --> E[System validates video<br/>Full court view, 720p+]
    D --> E
    E --> F{Valid?}
    F -->|No| G[Error: Invalid video format/angle]
    F -->|Yes| H[Processing starts<br/>Batch queue]
    H --> I[Email: Processing started]
    I --> J[AI Analysis Pipeline<br/>2-4 hours]
    J --> K[Email: Analysis complete<br/>YouTube link + PDF]
```

**Acceptance Criteria**:
- [ ] System monitors default input folder for new .mp4/.avi files
- [ ] Fallback: User can manually select video from input folder via simple UI/CLI
- [ ] Video validation: Minimum 720p resolution, 24fps, full court visible
- [ ] Email notifications at start and completion of processing
- [ ] Processing time: <4 hours for 30-minute game video

**Edge Cases**:
- Partial court view → Error message with guidance
- Multiple videos in folder → Process in alphabetical order
- Video >1 hour → Warning about longer processing time
- Low resolution <720p → Warning but allow processing

---

### Story 1.2: View Annotated Video with Shot Labels

**As a player**, I want to watch my game video with AI-generated shot labels and statistics so that I can see exactly what happened in each rally.

**Video Overlay Requirements**:

```mermaid
graph LR
    A[Original Video] --> B[Add Court Keypoints<br/>14 points + court lines]
    B --> C[Add Player Bounding Boxes<br/>ID 1-4 labels]
    C --> D[Add Ball Tracking<br/>Yellow dot + trajectory]
    D --> E[Add Shot Labels<br/>DINK, DRIVE, VOLLEY, etc.]
    E --> F[Add Mini Court<br/>Player positions]
    F --> G[Add Live Stats<br/>Shot count, speed, rally#]
    G --> H[Add Frame Counter<br/>Top left corner]
    H --> I[Annotated Output Video]
```

**Acceptance Criteria**:
- [ ] Court keypoints (14 points) are marked and connected to show court boundaries
- [ ] Each player has consistent bounding box with ID (1-4) throughout video
- [ ] Ball is tracked with yellow circle, shows trajectory trail
- [ ] Shot type label appears when ball is hit (1-second duration)
- [ ] Mini-court in corner shows player positions in real-time
- [ ] Stats panel shows: Current rally length, shot counts by type, avg speeds
- [ ] Video uploaded to YouTube (unlisted) with descriptive title

**Edge Cases**:
- Ball occlusion (behind player) → Interpolate trajectory
- Player ID swap → Re-identify using court position heuristics
- Shot label overlap → Stack labels vertically

---

### Story 1.3: Analyze PDF Report with Statistics

**As a player**, I want a PDF report with charts and statistics so that I can review my performance offline and share with my coach.

**Report Structure**:

```mermaid
graph TD
    A[PDF Report] --> B[Cover Page<br/>Game date, players, DUPR]
    B --> C[Summary Stats<br/>Win/loss, total rallies, avg rally length]
    C --> D[Shot Breakdown<br/>Pie chart by type]
    D --> E[Player Comparison Table<br/>All 4 players stats]
    E --> F[Court Positioning Heatmap<br/>Where each player spent time]
    F --> G[Shot Speed Analysis<br/>Bar chart: dink/drive speeds]
    G --> H[Matchup Analysis<br/>vs opponent DUPR]
    H --> I[Key Insights<br/>Top 3 strengths/weaknesses]
```

**Acceptance Criteria**:
- [ ] PDF generated automatically after video processing
- [ ] Contains 8-12 pages with visualizations
- [ ] Player names or IDs clearly labeled
- [ ] DUPR-based comparison (if provided): "Your dink speed vs 4.0 avg"
- [ ] Insights section highlights: Most common error type, strongest shot, court positioning habits

**Edge Cases**:
- Missing DUPR → Skip benchmarking section
- Singles game (2 players) → Simplified comparison
- Very short game (<5 rallies) → Warning about statistical significance

---

## Epic 2: Shot Detection & Classification

### Story 2.1: Detect and Classify Basic Shots

**As the system**, I need to accurately identify shot types so that users receive meaningful statistics.

**Shot Classification Logic**:

```mermaid
flowchart TD
    A[Ball Hit Detected] --> B{Ball Speed}
    B -->|< 25 mph| C[Likely DINK]
    B -->|25-40 mph| D{Player Position}
    B -->|> 40 mph| E[Likely DRIVE]

    D -->|In Kitchen Zone| F[VOLLEY]
    D -->|Behind Kitchen| G[GROUNDSTROKE]

    C --> H{Verify Court Position}
    H -->|Near Kitchen| I[✓ DINK]
    H -->|Backcourt| J[SOFT DRIVE/DROP]

    E --> K{Ball Trajectory}
    K -->|High Arc| L[LOB]
    K -->|Low/Flat| M[✓ DRIVE]

    F --> N[✓ VOLLEY]
    G --> N
```

**Technical Implementation**:
- **Speed Calculation**: Use ball position delta between frames + FPS + court dimensions
- **Court Zones**: Kitchen (within 7ft of net), Mid-court (7-15ft), Backcourt (15-22ft)
- **Trajectory Analysis**: Fit parabola to ball path, measure arc height

**Acceptance Criteria**:
- [ ] Dink detection: >90% accuracy (speed <25mph + kitchen zone)
- [ ] Drive detection: >85% accuracy (speed >40mph + low trajectory)
- [ ] Volley detection: >80% accuracy (player in kitchen + no bounce)
- [ ] Serve detection: >95% accuracy (first shot of rally from backcourt)
- [ ] Error detection: >85% accuracy (ball out of bounds or into net)

**Phase 2 (Advanced Shots)**:
- Spin detection (top spin vs back spin) - requires paddle tracking
- ATP (Around The Post) - ball path outside net posts
- Reset shots - high ball returned low and controlled
- Erne - advanced volley from outside court

---

### Story 2.2: Track Rally Flow and Winners/Errors

**As a player**, I want to know who won each rally and why so that I can understand point outcomes.

**Rally Analysis Logic**:

```mermaid
sequenceDiagram
    participant S as Serve
    participant P1 as Player 1
    participant P2 as Player 2
    participant P3 as Player 3
    participant P4 as Player 4
    participant SYS as Analysis System

    S->>P2: Serve detected
    P2->>P1: Return
    P1->>P4: Dink
    P4->>P3: Dink
    P3->>P4: Drive (40 mph)
    P4->>SYS: Error - Ball into net
    SYS->>SYS: Rally End: Winner = Team A (P1+P3)
    SYS->>SYS: Error Type: Unforced (high-speed drive into net)
    SYS->>SYS: Rally Length: 5 shots
```

**Acceptance Criteria**:
- [ ] Serve always initiates new rally
- [ ] Rally ends detected: Ball out of bounds, ball in net, no return within 3 seconds
- [ ] Winner/loser determined by team that hit last successful shot
- [ ] Error classification: Unforced (hit into net/out) vs Forced (opponent winner)
- [ ] Rally statistics: Length (shot count), duration (seconds), avg shot speed

---

## Epic 3: Player Tracking & Identification

### Story 3.1: Track All 4 Players in Doubles

**As the system**, I need to maintain consistent player IDs throughout the game so that individual statistics are accurate.

**Player Tracking Architecture**:

```mermaid
graph TB
    A[Video Frame] --> B[YOLO Detection<br/>All 'person' objects]
    B --> C{First Frame?}
    C -->|Yes| D[Assign IDs 1-4<br/>Based on court position]
    C -->|No| E[Match to existing IDs<br/>Using position + appearance]

    D --> F[ID Assignment Logic]
    F --> G[Top-left = Player 1<br/>Top-right = Player 2<br/>Bottom-left = Player 3<br/>Bottom-right = Player 4]

    E --> H{ID Confidence}
    H -->|High >80%| I[Maintain ID]
    H -->|Low <80%| J[Re-identify using<br/>court position heuristics]

    J --> K[Check proximity to<br/>previous position]
    K --> I

    I --> L[Update Player Position<br/>Store in tracking dict]
```

**Acceptance Criteria**:
- [ ] All 4 players detected in first frame (or first frame with all visible)
- [ ] Player IDs persist across >90% of frames
- [ ] ID swap detection: If player crosses court, re-assign based on position
- [ ] Occlusion handling: If player disappears <2 seconds, interpolate position
- [ ] Position history: Store last 10 frames for smoothing and re-identification

**Edge Cases**:
- Players swap sides (switch games) → Re-assign IDs based on new positions
- Referee/bystander in frame → Filter by court boundaries
- Player leaves court (retrieving ball) → Mark as "off-court", resume ID on return

---

### Story 3.2: Manual Player Assignment (Phase 2)

**As a player**, I want to identify which player is me so that my personal stats are highlighted in the report.

**User Assignment Flow** (deferred to Phase 2):
```mermaid
graph LR
    A[Processing Complete] --> B[Show first frame with<br/>4 players labeled 1-4]
    B --> C[User clicks on themselves]
    C --> D[User enters name + DUPR]
    D --> E[Optionally: Click partner,<br/>enter opponent names]
    E --> F[Re-generate report with<br/>personalized stats]
```

---

# System Architecture

## High-Level Architecture

```mermaid
graph TB
    subgraph "Input Layer"
        VID[Video Input Folder]
        USER[User Interface<br/>CLI/Simple Web]
    end

    subgraph "Processing Pipeline"
        LOAD[Video Loader<br/>cv2.VideoCapture]

        subgraph "AI Models"
            COURT[Court Keypoint Detector<br/>ResNet50]
            PLAYER[Player Tracker<br/>YOLO v8]
            BALL[Ball Tracker<br/>YOLO v5 Fine-tuned]
        end

        subgraph "Analysis Engine"
            SHOT[Shot Classifier<br/>Speed + Position Rules]
            RALLY[Rally Analyzer<br/>Winner/Error Logic]
            STATS[Statistics Calculator<br/>Pandas DataFrames]
        end

        subgraph "Output Generation"
            ANNOT[Video Annotator<br/>OpenCV Overlays]
            PDF[PDF Generator<br/>matplotlib + reportlab]
            YT[YouTube Uploader<br/>YouTube API]
        end
    end

    subgraph "Data Layer"
        DB[(SQLite Database<br/>Games, Players, Stats)]
        CACHE[(File Cache<br/>Pickle Stubs)]
    end

    VID --> LOAD
    USER --> LOAD

    LOAD --> COURT
    LOAD --> PLAYER
    LOAD --> BALL

    COURT --> SHOT
    PLAYER --> SHOT
    BALL --> SHOT

    SHOT --> RALLY
    RALLY --> STATS

    STATS --> ANNOT
    STATS --> PDF
    ANNOT --> YT

    PLAYER --> CACHE
    BALL --> CACHE
    STATS --> DB
```

## Component Breakdown

### Frontend Components (Minimal for MVP)

**1. Video Input Handler**
- **Purpose**: Monitor input folder or accept manual video selection
- **Tech Stack**: Python watchdog (folder monitor) or simple CLI with `input()`
- **Files**: `src/input_handler.py`

**2. Progress Notifier**
- **Purpose**: Send email notifications at processing milestones
- **Tech Stack**: smtplib (Gmail SMTP)
- **Files**: `src/notifier.py`

### Backend Services (Core ML Pipeline)

**1. Court Keypoint Detector**
- **Purpose**: Detect 14 court keypoints for perspective transformation
- **Model**: ResNet50 (pre-trained: `src/ai_models/pb_14_kp_best_model250914.pth`)
- **Input**: First video frame (1920x1080 RGB)
- **Output**: Array of 14 (x,y) coordinates
- **Files**: `src/court_line_detector/court_line_detector.py`
- **Court Dimensions & Keypoints Configuration**:
```python
# Pickleball Court Dimensions (in feet and inches)
PICKLEBALL_COURT_WIDTH_FEET = 20
PICKLEBALL_COURT_LENGTH_FEET = 44
PICKLEBALL_COURT_WIDTH_INCHES = 240  # 20 feet * 12 inches
PICKLEBALL_COURT_LENGTH_INCHES = 528  # 44 feet * 12 inches

# Kitchen (Non-Volley Zone) Dimensions
KITCHEN_DEPTH_FEET = 7
KITCHEN_DEPTH_INCHES = 84  # 7 feet * 12 inches

# Service Box Dimensions
SERVICE_BOX_WIDTH_FEET = 10  # Half court width
SERVICE_BOX_WIDTH_INCHES = 120  # 10 feet * 12 inches
SERVICE_BOX_LENGTH_FEET = 7
SERVICE_BOX_LENGTH_INCHES = 84  # 7 feet * 12 inches

# Net Position (center of court)
NET_POSITION_INCHES = PICKLEBALL_COURT_LENGTH_INCHES / 2  # 264 inches

# Pickleball Court Keypoints (14 points)
# Format: (x_inches, y_inches) - origin at bottom-left corner
PICKLEBALL_COURT_KEYPOINTS = [
    # Court corners (4 points)
    (0, 0),                                    # 0: Bottom-left corner
    (PICKLEBALL_COURT_WIDTH_INCHES, 0),        # 1: Bottom-right corner
    (PICKLEBALL_COURT_WIDTH_INCHES, PICKLEBALL_COURT_LENGTH_INCHES),  # 2: Top-right corner
    (0, PICKLEBALL_COURT_LENGTH_INCHES),       # 3: Top-left corner

    # Kitchen line corners (4 points)
    (0, NET_POSITION_INCHES - KITCHEN_DEPTH_INCHES),           # 4: Left kitchen line (bottom)
    (PICKLEBALL_COURT_WIDTH_INCHES, NET_POSITION_INCHES - KITCHEN_DEPTH_INCHES),  # 5: Right kitchen line (bottom)
    (0, NET_POSITION_INCHES + KITCHEN_DEPTH_INCHES),           # 6: Left kitchen line (top)
    (PICKLEBALL_COURT_WIDTH_INCHES, NET_POSITION_INCHES + KITCHEN_DEPTH_INCHES),  # 7: Right kitchen line (top)

    # Center line endpoints (2 points)
    (PICKLEBALL_COURT_WIDTH_INCHES / 2, 0),           # 8: Center line (bottom)
    (PICKLEBALL_COURT_WIDTH_INCHES / 2, PICKLEBALL_COURT_LENGTH_INCHES),  # 9: Center line (top)

    # Net line endpoints (2 points)
    (0, NET_POSITION_INCHES),           # 10: Net line (left)
    (PICKLEBALL_COURT_WIDTH_INCHES, NET_POSITION_INCHES),  # 11: Net line (right)

    # Kitchen line centers (2 points) - Critical for kitchen violation detection
    (PICKLEBALL_COURT_WIDTH_INCHES / 2, NET_POSITION_INCHES - KITCHEN_DEPTH_INCHES),  # 12: Bottom kitchen line center
    (PICKLEBALL_COURT_WIDTH_INCHES / 2, NET_POSITION_INCHES + KITCHEN_DEPTH_INCHES),  # 13: Top kitchen line center
]

# Keypoint descriptions for reference
KEYPOINT_DESCRIPTIONS = {
    0: "Bottom-left corner",
    1: "Bottom-right corner",
    2: "Top-right corner",
    3: "Top-left corner",
    4: "Left kitchen line (bottom)",
    5: "Right kitchen line (bottom)",
    6: "Left kitchen line (top)",
    7: "Right kitchen line (top)",
    8: "Center line (bottom)",
    9: "Center line (top)",
    10: "Net line (left)",
    11: "Net line (right)",
    12: "Bottom kitchen line center",
    13: "Top kitchen line center"
}
```

**2. Player Tracker**
- **Purpose**: Detect and track all players across frames
- **Model**: YOLO v8x (pre-trained on COCO 'person' class)
- **Input**: Video frames
- **Output**: Dict of {player_id: bbox} per frame
- **Optimizations**:
  - Read from pickle stub for re-processing
  - Track only top 4 closest players to court
- **Files**: `src/trackers/player_tracker.py`

**3. Ball Tracker**
- **Purpose**: Detect pickleball across frames, interpolate occlusions
- **Model**: YOLO v5 fine-tuned (`src/ai_models/yolo5_pickleball_last.pt`)
- **Input**: Video frames
- **Output**: Dict of {frame_num: ball_bbox} with interpolation
- **Challenges**:
  - Small ball size (40mm vs tennis 67mm)
  - Occlusion by players/net
  - Fast movement (blur)
- **Files**: `src/trackers/ball_tracker.py`

**4. Shot Classifier**
- **Purpose**: Classify each detected shot into type (dink, drive, volley, serve, error)
- **Logic**: Rule-based system using:
  - Ball speed (calculated from position delta)
  - Player position (kitchen zone vs backcourt)
  - Ball trajectory (arc height, direction)
  - Rally context (first shot = serve)
- **Files**: `src/analysis/shot_classifier.py`

**5. Rally Analyzer**
- **Purpose**: Group shots into rallies, determine winners/errors
- **Logic**:
  - Rally starts: Serve detected
  - Rally ends: Ball out/net, >3 sec gap, or frame boundary
  - Winner: Team that hit last successful shot
  - Error type: Ball position (out/net) + shot speed (unforced if slow)
- **Files**: `src/analysis/rally_analyzer.py`

**6. Statistics Calculator**
- **Purpose**: Aggregate shot data into player statistics
- **Calculations**:
  - Shot counts by type (per player)
  - Avg/max speeds (dinks, drives, serves)
  - Rally length distribution
  - Court positioning heatmap (time spent in each zone)
  - Winner/error ratios
  - DUPR matchup comparison (if provided)
- **Tech**: Pandas DataFrames
- **Files**: `src/analysis/stats_calculator.py`

### Output Generation Services

**1. Video Annotator**
- **Purpose**: Overlay bounding boxes, labels, mini-court, stats on original video
- **Tech**: OpenCV (cv2.putText, cv2.rectangle, cv2.circle)
- **Overlays**:
  - Player bounding boxes (red) with ID labels
  - Ball tracking (yellow circle + trajectory trail)
  - Shot type labels (1-second display on hit)
  - Mini-court diagram (top-right corner)
  - Live stats panel (top-left corner)
  - Frame counter
- **Files**: `src/output/video_annotator.py`

**2. PDF Report Generator**
- **Purpose**: Create multi-page PDF with charts and insights
- **Tech**: matplotlib (charts) + reportlab (PDF assembly)
- **Sections**:
  - Cover page (game info, player names/DUPR)
  - Summary stats table
  - Shot breakdown pie chart
  - Player comparison bar charts
  - Court positioning heatmap
  - Speed analysis histograms
  - Matchup insights (if DUPR provided)
- **Files**: `src/output/pdf_generator.py`

**3. YouTube Uploader**
- **Purpose**: Upload annotated video to YouTube with metadata
- **Tech**: Google YouTube Data API v3
- **Metadata**:
  - Title: "Pickleball Game Analysis - [Date] - Players [IDs]"
  - Description: Game summary, player stats, link to PDF
  - Privacy: Unlisted (not public, but shareable via link)
  - Category: Sports
- **Files**: `src/output/youtube_uploader.py`

---

## Data Models

### Database Schema (SQLite)

```mermaid
erDiagram
    GAME ||--o{ PLAYER_GAME : "has players"
    GAME ||--o{ RALLY : "contains"
    RALLY ||--o{ SHOT : "contains"
    PLAYER_GAME ||--o{ SHOT : "hits"

    GAME {
        int id PK
        string video_path
        datetime processed_at
        string youtube_url
        string pdf_path
        int total_rallies
        int total_shots
        float duration_seconds
    }

    PLAYER_GAME {
        int id PK
        int game_id FK
        int player_number "1-4"
        string player_name "optional"
        float dupr_rating "optional"
        int total_shots
        int dinks
        int drives
        int volleys
        int serves
        int errors
        float avg_dink_speed
        float avg_drive_speed
    }

    RALLY {
        int id PK
        int game_id FK
        int rally_number
        int start_frame
        int end_frame
        int shot_count
        float duration_seconds
        int winning_team "1 or 2"
        string end_type "winner, error_net, error_out"
    }

    SHOT {
        int id PK
        int rally_id FK
        int player_game_id FK
        int frame_number
        string shot_type "dink, drive, volley, serve, error"
        float speed_mph
        string court_zone "kitchen, mid, backcourt"
        float ball_x
        float ball_y
    }
```

### File Structures

**Pickle Cache (for re-processing)**:
```python
# tracker_stubs/player_detections.pkl
[
    {1: [x1, y1, x2, y2], 2: [x1, y1, x2, y2], ...},  # Frame 0
    {1: [x1, y1, x2, y2], 2: [x1, y1, x2, y2], ...},  # Frame 1
    ...
]

# tracker_stubs/ball_detections.pkl
[
    {1: [x, y, w, h]},  # Frame 0 (ball detected)
    None,               # Frame 1 (ball occluded)
    {1: [x, y, w, h]},  # Frame 2 (ball detected)
    ...
]
```

**Statistics DataFrame**:
```python
# Pandas DataFrame structure
player_stats_df = pd.DataFrame({
    'frame_num': [0, 1, 2, ...],
    'player_1_total_shots': [0, 0, 1, ...],
    'player_1_dinks': [0, 0, 1, ...],
    'player_1_avg_dink_speed': [0, 0, 22.5, ...],
    'player_2_total_shots': [0, 1, 1, ...],
    ...
})
```

---

# Technical Specifications

## AI Model Pipeline

### Processing Sequence Diagram

```mermaid
sequenceDiagram
    participant USER as User
    participant SYS as System
    participant COURT as Court Detector
    participant PLAYER as Player Tracker
    participant BALL as Ball Tracker
    participant CLASSIFY as Shot Classifier
    participant STATS as Stats Calculator
    participant OUT as Output Generator

    USER->>SYS: Place video in input folder
    SYS->>SYS: Detect new video file
    SYS->>USER: Email: Processing started

    SYS->>SYS: Load video frames (cv2)
    SYS->>COURT: Detect keypoints (frame 0)
    COURT-->>SYS: 14 (x,y) coordinates

    SYS->>PLAYER: Track players (all frames)
    PLAYER-->>SYS: {player_id: bbox} per frame

    SYS->>BALL: Track ball (all frames)
    BALL-->>SYS: {frame: ball_bbox} + interpolation

    SYS->>CLASSIFY: Classify shots
    CLASSIFY->>CLASSIFY: Calculate speeds from position delta
    CLASSIFY->>CLASSIFY: Determine court zones from keypoints
    CLASSIFY->>CLASSIFY: Apply shot type rules
    CLASSIFY-->>SYS: Shot type per ball hit

    SYS->>STATS: Calculate statistics
    STATS->>STATS: Aggregate by player
    STATS->>STATS: Generate rally summaries
    STATS->>STATS: Create heatmaps
    STATS-->>SYS: Stats DataFrame + insights

    SYS->>OUT: Generate annotated video
    OUT->>OUT: Draw bboxes, labels, mini-court
    OUT-->>SYS: output_video.mp4

    SYS->>OUT: Generate PDF report
    OUT->>OUT: Create charts with matplotlib
    OUT->>OUT: Assemble PDF with reportlab
    OUT-->>SYS: report.pdf

    SYS->>OUT: Upload to YouTube
    OUT->>OUT: Authenticate with API
    OUT->>OUT: Upload video + metadata
    OUT-->>SYS: YouTube URL

    SYS->>USER: Email: Complete (YouTube link + PDF)
```

---

## Shot Classification Algorithm

### Speed Calculation
```python
def calculate_ball_speed(ball_pos_start, ball_pos_end, frames_elapsed, court_width_meters=6.1):
    """
    Calculate ball speed in MPH

    Args:
        ball_pos_start: (x, y) in mini-court coordinates
        ball_pos_end: (x, y) in mini-court coordinates
        frames_elapsed: Number of frames between positions
        court_width_meters: Real-world court width (6.1m for pickleball)

    Returns:
        speed_mph: Ball speed in miles per hour
    """
    # Calculate pixel distance
    distance_pixels = math.sqrt(
        (ball_pos_end[0] - ball_pos_start[0])**2 +
        (ball_pos_end[1] - ball_pos_start[1])**2
    )

    # Convert pixels to meters using court width reference
    mini_court_width_pixels = 500  # Known mini-court rendering width
    meters_per_pixel = court_width_meters / mini_court_width_pixels
    distance_meters = distance_pixels * meters_per_pixel

    # Calculate speed
    time_seconds = frames_elapsed / 24  # Assuming 24 fps
    speed_mps = distance_meters / time_seconds
    speed_mph = speed_mps * 2.23694  # Convert m/s to mph

    return speed_mph
```

### Court Zone Detection
```python
def get_court_zone(player_bbox, court_keypoints):
    """
    Determine which zone of the court the player is in

    Zones:
        - Kitchen: Within 7ft (2.13m) of net
        - Mid-court: 7-15ft (2.13-4.57m) from net
        - Backcourt: 15-22ft (4.57-6.71m) from net

    Args:
        player_bbox: [x1, y1, x2, y2] bounding box
        court_keypoints: Array of 14 (x,y) court boundary points

    Returns:
        zone: 'kitchen', 'mid', or 'backcourt'
    """
    # Get player foot position (bottom center of bbox)
    player_foot_x = (player_bbox[0] + player_bbox[2]) / 2
    player_foot_y = player_bbox[3]

    # Transform to mini-court coordinates using court keypoints
    player_mini_pos = transform_to_mini_court(player_foot_x, player_foot_y, court_keypoints)

    # Calculate distance from net (net is at y=0.5 in normalized mini-court)
    distance_from_net_normalized = abs(player_mini_pos[1] - 0.5)

    # Thresholds based on court proportions
    KITCHEN_THRESHOLD = 0.15  # 7ft / 44ft total length
    MID_THRESHOLD = 0.35      # 15ft / 44ft total length

    if distance_from_net_normalized < KITCHEN_THRESHOLD:
        return 'kitchen'
    elif distance_from_net_normalized < MID_THRESHOLD:
        return 'mid'
    else:
        return 'backcourt'
```

### Shot Type Classification
```python
def classify_shot(ball_speed_mph, player_zone, ball_trajectory, rally_context):
    """
    Classify shot type based on multiple features

    Args:
        ball_speed_mph: Calculated ball speed
        player_zone: 'kitchen', 'mid', or 'backcourt'
        ball_trajectory: 'high_arc', 'low_flat', or 'downward'
        rally_context: {'is_serve': bool, 'shot_number': int}

    Returns:
        shot_type: 'serve', 'dink', 'drive', 'volley', 'lob', 'error'
    """
    # Serve detection (always first shot of rally)
    if rally_context['is_serve']:
        return 'serve'

    # Error detection (ball out of bounds or in net)
    if ball_trajectory == 'error_net' or ball_trajectory == 'error_out':
        return 'error'

    # Speed-based primary classification
    if ball_speed_mph < 25:
        # Slow shots
        if player_zone == 'kitchen':
            return 'dink'
        elif ball_trajectory == 'high_arc':
            return 'lob'
        else:
            return 'drop_shot'

    elif ball_speed_mph > 40:
        # Fast shots
        if player_zone == 'kitchen':
            return 'speedup'  # Kitchen attack
        else:
            return 'drive'

    else:
        # Medium speed (25-40 mph)
        if player_zone == 'kitchen' and ball_trajectory == 'downward':
            return 'volley'
        else:
            return 'groundstroke'
```

---

## API Design (Future Web Interface)

### Endpoints (Phase 2 - Not MVP)

**POST /api/games/upload**
- **Purpose**: Upload game video for processing
- **Request**: Multipart form with video file + metadata
- **Response**: `{game_id: string, status: "queued", estimated_time: "2-4 hours"}`

**GET /api/games/{game_id}/status**
- **Purpose**: Check processing status
- **Response**: `{status: "processing", progress: 45, current_step: "shot_classification"}`

**GET /api/games/{game_id}/results**
- **Purpose**: Retrieve analysis results
- **Response**: `{youtube_url: string, pdf_url: string, stats: {...}}`

---

# Implementation Strategy

## Development Phases

```mermaid
graph LR
    A[Week 1<br/>Foundation] --> B[Week 2<br/>Core Detection]
    B --> C[Week 3<br/>Analysis & Stats]
    C --> D[Week 4<br/>Output & Testing]

    A -.- E[Setup project structure<br/>Install dependencies<br/>Test reference models]
    B -.- F[Adapt tennis code<br/>Integrate PB models<br/>Player + ball tracking]
    C -.- G[Shot classification<br/>Rally analysis<br/>Stats calculation]
    D -.- H[Video annotation<br/>PDF generation<br/>YouTube upload<br/>End-to-end testing]
```

---

## Week-by-Week Implementation Plan

### Week 1: Foundation & Setup

**Objectives**:
- Set up project structure (based on tennis analysis code)
- Integrate pickleball-specific models
- Validate models work with sample video

**Tasks**:
1. **Project Setup** (Day 1-2)
   - Copy tennis analysis codebase as template
   - Set up virtual environment with dependencies
   - Create folder structure:
     ```
     pickleball_review/
     └── src/
         ├── ai_models/           # Pre-trained models
         ├── trackers/            # Player & ball tracking
         ├── court_line_detector/ # Court keypoint detection
         ├── analysis/            # Shot & rally classification
         ├── output/              # Video/PDF/YouTube generation
         ├── utils/               # Helper functions
         ├── input_videos/
         ├── output_videos/
         ├── reports/
         ├── tracker_stubs/       # Pickle cache
         └── main.py
     ```

2. **Model Integration** (Day 3-4)
   - Load ResNet50 court keypoint model (`pb_14_kp_best_model250914.pth`)
   - Test with first frame of sample video
   - Verify 14 keypoints detected correctly
   - **Test player detection models** (select best performing):
     - YOLOv8x (highest accuracy, slower)
     - YOLOv8l (balanced accuracy/speed)
     - YOLOv8m (faster, good accuracy)
     - Test each on sample frames with 4 players
     - Measure: Detection rate (>95%), inference speed (target >10 fps), tracking consistency
     - Select model based on accuracy/speed tradeoff
   - Load YOLO pickleball model (`yolo5_pickleball_last.pt`)
   - Test ball detection on sample frames
   - Measure detection accuracy (aim for >80%)

3. **Sample Video Processing** (Day 5-7)
   - Select 1 sample pickleball game video (5-10 minutes)
   - Run tennis analysis code as-is
   - Identify what needs adaptation:
     - Court dimensions (pickleball vs tennis)
     - Ball size/appearance differences
     - Player count (4 vs 2)
   - Document required changes

**Validation**:
```bash
# Test court keypoint detection
python test_court_detector.py --video input_videos/sample.mp4
# Expected: 14 keypoints visualized on first frame

# Test player detection models
python test_player_detector.py --video input_videos/sample.mp4 --models yolov8x,yolov8l,yolov8m --frames 0-100
# Expected: All 4 players detected consistently (>95%), compare FPS for each model
# Output: Model comparison report with accuracy and speed metrics

# Test ball detection
python test_ball_tracker.py --video input_videos/sample.mp4 --frames 0-100
# Expected: Ball detected in >80% of frames

# Benchmark processing speed
python benchmark.py --video input_videos/sample.mp4
# Expected: Process 24 fps video at >10 fps (allows 2.4x slowdown)
```

**Deliverables**:
- Working environment with all dependencies
- Court keypoint detector validated
- Player detection model selected and validated (YOLOv8x/l/m)
- Ball detector validated
- Baseline processing speed measured

---

### Week 2: Core Detection - Player & Ball Tracking

**Objectives**:
- Adapt player tracker for 4-player doubles
- Integrate pickleball ball tracker
- Achieve consistent player ID tracking

**Tasks**:
1. **Player Tracking Adaptation** (Day 8-10)
   - Modify `player_tracker.py` from tennis code
   - Change: Track 4 players instead of 2
   - Implement ID assignment logic:
     ```python
     def assign_initial_ids(player_detections, court_keypoints):
         # Sort by position: top-left=1, top-right=2, bottom-left=3, bottom-right=4
         positions = []
         for track_id, bbox in player_detections.items():
             center = get_center_of_bbox(bbox)
             positions.append((track_id, center[0], center[1]))

         # Sort by y (top to bottom), then x (left to right)
         positions.sort(key=lambda p: (p[2], p[1]))

         # Assign IDs 1-4
         id_mapping = {positions[i][0]: i+1 for i in range(4)}
         return id_mapping
     ```
   - Test on sample video, verify IDs stay consistent

2. **Ball Tracking Integration** (Day 11-12)
   - Replace tennis ball tracker with pickleball model
   - Adapt interpolation for smaller ball (more occlusion)
   - Implement trajectory smoothing (ball moves faster in pickleball)
   - Test on sample video, measure detection rate

3. **Court Zone Mapping** (Day 13-14)
   - Use court keypoints to define kitchen zone boundaries
   - Implement `get_court_zone()` function
   - Create mini-court visualization (adapt from tennis code)
   - Test zone detection accuracy (manually verify 20 frames)

**Validation**:
```bash
# Test player tracking
python test_player_tracking.py --video input_videos/sample.mp4
# Expected: 4 players tracked, IDs consistent across >90% of rallies

# Test ball tracking
python test_ball_tracking.py --video input_videos/sample.mp4
# Expected: Ball detected/interpolated in >85% of frames, smooth trajectory

# Test zone detection
python test_zone_detection.py --video input_videos/sample.mp4
# Expected: Player zones correct in manual spot-check (20 frames)
```

**Deliverables**:
- 4-player tracking working
- Pickleball ball tracking working
- Court zone detection functional

---

### Week 3: Analysis Engine - Shot Classification & Statistics

**Objectives**:
- Implement shot classification algorithm
- Build rally analysis logic
- Generate player statistics

**Tasks**:
1. **Shot Classification** (Day 15-17)
   - Implement speed calculation function
   - Implement shot type classification rules
   - Detect shot events (ball hit by player)
   - Test on sample video, manually verify 50 shots

2. **Rally Analysis** (Day 18-19)
   - Detect rally start (serve) and end (error/winner)
   - Group shots into rallies
   - Determine rally winners
   - Calculate rally statistics (length, duration)

3. **Statistics Calculation** (Day 20-21)
   - Aggregate shot data by player
   - Calculate per-player metrics:
     - Shot counts by type
     - Average speeds
     - Court positioning heatmap
     - Winner/error ratios
   - Create Pandas DataFrame structure
   - Implement DUPR comparison (if provided)

**Validation**:
```bash
# Test shot classification
python test_shot_classifier.py --video input_videos/sample.mp4
# Expected: >85% accuracy on manual labeled sample (50 shots)

# Test rally analysis
python test_rally_analyzer.py --video input_videos/sample.mp4
# Expected: Rally boundaries correct, winners identified accurately

# Test stats calculation
python test_stats.py --video input_videos/sample.mp4
# Expected: Stats DataFrame populated, all metrics calculated
```

**Deliverables**:
- Shot classification working with >85% accuracy
- Rally analysis functional
- Statistics calculation complete

---

### Week 4: Output Generation & End-to-End Testing

**Objectives**:
- Create annotated video output
- Generate PDF report
- Upload to YouTube
- Complete end-to-end pipeline

**Tasks**:
1. **Video Annotation** (Day 22-24)
   - Draw player bounding boxes with IDs
   - Draw ball tracking with trajectory
   - Add shot type labels (appear on hit)
   - Add mini-court diagram
   - Add live stats panel
   - Test rendering performance (should process at >5 fps)

2. **PDF Report Generation** (Day 25-26)
   - Create report template
   - Generate charts with matplotlib:
     - Shot breakdown pie chart
     - Speed comparison bar chart
     - Court positioning heatmap
   - Assemble PDF with reportlab
   - Test with sample video stats

3. **YouTube Upload** (Day 27-28)
   - Set up YouTube API credentials
   - Implement upload function
   - Test upload with sample video
   - Verify metadata and privacy settings (unlisted)

4. **End-to-End Testing** (Day 29-30)
   - Run full pipeline on 3 different game videos
   - Measure processing time (target: <4 hours for 30-min video)
   - Verify outputs:
     - Annotated video plays correctly
     - PDF report contains all sections
     - YouTube upload succeeds
   - Fix any bugs or performance issues

**Validation**:
```bash
# Test full pipeline
python main.py --video input_videos/game1.mp4 --dupr 4.0
# Expected:
#   - Annotated video in output_videos/
#   - PDF report in reports/
#   - YouTube URL printed
#   - Processing time <4 hours

# Test batch processing
python batch_process.py --folder input_videos/
# Expected: All videos processed overnight
```

**Deliverables**:
- Annotated video generation working
- PDF report generation working
- YouTube upload working
- Complete end-to-end pipeline functional
- 3 sample videos fully processed

---

## Implementation Priorities

**MUST HAVE (MVP - Week 1-4)**:
1. ✅ Player tracking (4 players, consistent IDs)
2. ✅ Ball tracking (with interpolation)
3. ✅ Court zone detection (kitchen, mid, backcourt)
4. ✅ Basic shot classification (dink, drive, volley, serve, error)
5. ✅ Rally analysis (start/end, winner/loser)
6. ✅ Statistics calculation (shot counts, speeds, rally length)
7. ✅ Annotated video output
8. ✅ PDF report with charts
9. ✅ YouTube upload

**SHOULD HAVE (Phase 2 - Month 2)**:
- Advanced shot detection (speedup, reset, ATP)
- Spin detection (top spin, back spin)
- "Good/bad" shot classification
- Player name/DUPR assignment UI
- Historical tracking (compare to past games)
- Highlight reel generation

**COULD HAVE (Phase 3 - Month 3+)**:
- Web upload interface
- Real-time processing
- Drill video analysis (partial court)
- Coach dashboard (multi-player comparison)
- Tactical recommendations
- Mobile app

---

# Challenges & Validation

## Technical Risks & Mitigations

### Risk 1: Ball Detection Accuracy

**Problem**: Pickleball is smaller than tennis ball, moves faster, occludes frequently

**Impact**: If ball detection <70%, shot classification fails

**Mitigation**:
- Use fine-tuned YOLO model (already trained)
- Implement aggressive interpolation (fill gaps up to 10 frames)
- Fallback: Manual annotation tool for critical shots (Phase 2)
- Acceptance criteria: >80% detection rate

**Validation**:
```bash
# Measure ball detection accuracy on labeled test set
python evaluate_ball_tracker.py --test_videos test_set/ --ground_truth labels.json
# Expected: Precision >80%, Recall >80%
```

---

### Risk 2: Player ID Consistency

**Problem**: Players move around court, swap sides, occlude each other

**Impact**: Player stats get mixed up, unusable data

**Mitigation**:
- Use position + appearance features (YOLO provides feature vectors)
- Re-identification when ID confidence <80%
- Pickle cache allows re-processing with manual corrections (Phase 2)
- Acceptance criteria: >90% ID consistency across full game

**Validation**:
```bash
# Measure ID consistency
python evaluate_player_tracking.py --video input_videos/test_game.mp4 --ground_truth player_ids.json
# Expected: ID swap rate <10%
```

---

### Risk 3: Shot Classification Accuracy

**Problem**: Rule-based classifier may not handle edge cases (e.g., soft drive vs fast dink)

**Impact**: Incorrect stats, user loses trust

**Mitigation**:
- Start with conservative thresholds (clear-cut shots only)
- Label "uncertain" shots separately (Phase 2)
- Future: Train ML classifier on labeled dataset (requires 1000+ labeled shots)
- Acceptance criteria: >85% accuracy on manual labeled test set

**Validation**:
```bash
# Manual labeling and comparison
python label_shots.py --video input_videos/sample.mp4 --output labels/sample.json
python evaluate_classifier.py --predictions predictions.json --ground_truth labels/sample.json
# Expected: Accuracy >85%, Confusion matrix shows clear patterns
```

---

### Risk 4: Processing Speed

**Problem**: ML models may process too slowly (>10 hours for 30-min video)

**Impact**: Batch processing becomes impractical

**Mitigation**:
- Use GPU acceleration (CUDA)
- Optimize frame sampling (process every 2nd frame if >30fps source)
- Use pickle stubs to cache intermediate results
- Parallel processing: Court detection + player tracking simultaneously
- Acceptance criteria: <4 hours for 30-min video on mid-range GPU

**Validation**:
```bash
# Benchmark processing time
python benchmark.py --video input_videos/30min_game.mp4 --gpu
# Expected: Total time <4 hours, breakdown by stage
```

---

### Risk 5: Model File Sizes & Deployment

**Problem**: YOLO + ResNet models are large (>100MB each)

**Impact**: Difficult to share codebase, slow loading

**Mitigation**:
- Use Git LFS for model files
- Provide download script for models
- Consider model quantization for inference speedup (Phase 2)
- Host models on cloud storage (Google Drive backup)

**Validation**:
```bash
# Test model loading time
python test_model_loading.py
# Expected: All models load in <30 seconds
```

---

## Edge Cases & Error Scenarios

### Edge Case 1: Partial Court Occlusion

**Scenario**: Tree/pole partially blocks court view

**Handling**:
- Court keypoint detector will fail (confidence <50%)
- **Error**: Display "Unable to detect court boundaries - ensure full court is visible"
- **Validation**: Test with 3 videos with partial occlusion

### Edge Case 2: Very Short Game (<5 Rallies)

**Scenario**: Practice game with only a few points

**Handling**:
- PDF report includes warning: "Limited data - stats may not be representative"
- Show raw counts instead of averages
- **Validation**: Process 1-minute video with 3 rallies

### Edge Case 3: Player Leaves Court

**Scenario**: Player retrieves ball out of bounds

**Handling**:
- Mark player as "off-court" if outside court boundaries >2 seconds
- Resume ID tracking when player returns to court
- **Validation**: Test with video where player retrieves ball

### Edge Case 4: Referee/Bystander in Frame

**Scenario**: Additional person detected near court

**Handling**:
- Filter detections: Only track persons within court boundary polygon
- If >4 players detected, choose 4 closest to court center
- **Validation**: Test with video containing referee

### Edge Case 5: Video Quality Issues

**Scenario**: Low resolution (<720p), poor lighting, camera shake

**Handling**:
- Pre-processing: Check resolution, reject if <480p
- Warning if 480p-720p: "Low resolution may reduce accuracy"
- No special handling for lighting/shake in MVP (future: enhancement filters)
- **Validation**: Test with 1080p, 720p, 480p videos

---

## Success Criteria

### Definition of Done (MVP - 1 Month)

**Technical Validation**:
- [x] All AI models integrated and functional
- [x] Player tracking: >90% ID consistency across 3 test videos
- [x] Ball tracking: >80% detection rate across 3 test videos
- [x] Shot classification: >85% accuracy on 50-shot labeled test set
- [x] Processing speed: <4 hours for 30-minute video
- [x] Output quality: Annotated video plays smoothly, PDF renders correctly
- [x] YouTube upload: Successfully uploads 3 test videos

**Functional Validation**:
- [x] Process 10 full game videos end-to-end without crashes
- [x] Generate PDF reports with all 8 sections populated
- [x] Statistics calculations verified against manual count (1 full game)
- [x] Court zone detection verified against manual labels (20 frames)
- [x] Rally boundaries correct in spot-check (5 games, 50 rallies total)

**User Validation**:
- [x] Share annotated video + PDF with 5 pickleball players
- [x] Gather feedback on accuracy and usefulness
- [x] 4 out of 5 users say stats are "mostly accurate" or better
- [x] 4 out of 5 users say they learned something new about their game

---

## Measurable Outcomes (3-6 Months Post-MVP)

**Adoption Metrics**:
- 100 videos analyzed
- 50 unique players
- 20 repeat users (processed >2 videos)

**Quality Metrics**:
- Average user rating: >4.0/5.0
- Shot classification accuracy: >90% (via ongoing manual validation)
- Processing success rate: >95% (videos complete without errors)

**Business Metrics**:
- 10 YouTube videos with >100 views each (organic reach)
- 5 user testimonials collected
- 3 identified premium features with user demand
- 1 partnership discussion with club/coach

---

# Appendices

## Appendix A: Shot Type Definitions (Pickleball-Specific)

### Dink
- **Definition**: Soft shot hit underhand near the net, landing in opponent's kitchen
- **Purpose**: Keep ball low and unattackable, slow pace
- **Characteristics**:
  - Speed: <25 mph
  - Arc: Low, just over net
  - Landing zone: Kitchen (within 7ft of net)
  - Player position: Kitchen zone

### Drive
- **Definition**: Powerful, hard-hit groundstroke or volley with low trajectory
- **Purpose**: Put pressure on opponent, force weak return
- **Characteristics**:
  - Speed: >40 mph
  - Arc: Low/flat trajectory
  - Landing zone: Backcourt (deep)
  - Player position: Any

### Volley
- **Definition**: Ball hit before it bounces
- **Characteristics**:
  - No bounce before contact
  - Player position: Typically kitchen zone
  - Speed: Variable (can be soft or hard)
  - **Subtypes** (Phase 2):
    - Kitchen speedup: Aggressive volley from kitchen
    - Mid-court volley: Transition shot

### Serve
- **Definition**: First shot to start rally
- **Rules**: Must be hit underhand, land in diagonal service box
- **Characteristics**:
  - Always first shot of rally
  - Player position: Behind baseline
  - Landing zone: Opponent's service box

### Error
- **Definition**: Shot that results in point loss
- **Types**:
  - Net error: Ball hits net and doesn't cross
  - Out error: Ball lands outside court boundaries
  - **Unforced**: Missed easy shot (slow ball, good positioning)
  - **Forced**: Caused by opponent's difficult shot

### Advanced Shots (Phase 2)

**Reset**
- High ball returned low and controlled
- Purpose: Neutralize opponent's attack
- Characteristics: High incoming speed (>40mph), low outgoing speed (<25mph)

**ATP (Around The Post)**
- Ball hit around net post (not over net)
- Legal if ball lands in opponent's court
- Characteristics: Ball trajectory goes outside net posts

**Erne**
- Volley hit from outside court (jumping from kitchen)
- Named after Erne Perry
- Characteristics: Player position outside court boundaries when hitting

**Top Spin vs Back Spin** (Phase 2)
- Requires paddle trajectory analysis
- Top spin: Paddle moves low to high, face closed
- Back spin: Paddle moves high to low, face open

---

## Appendix B: Reference Tennis Analysis Code Structure

**Source**: `ReferenceCodeSample/tennis_analysis-main/`

**Key Files to Adapt**:
```
main.py                          → Orchestrates full pipeline
trackers/player_tracker.py       → Adapt for 4 players
trackers/ball_tracker.py         → Replace with pickleball model
court_line_detector/court_line_detector.py → Use ResNet50 model
mini_court/mini_court.py         → Adapt for pickleball court dimensions
utils/bbox_utils.py              → Reuse bounding box utilities
utils/conversions.py             → Adapt for pickleball court (6.1m x 13.4m)
utils/player_stats_drawer_utils.py → Extend for 4-player stats
```

**Changes Required**:
1. Court dimensions: Tennis 23.77m x 8.23m → Pickleball 13.41m x 6.10m
2. Player count: 2 → 4
3. Ball model: Tennis YOLO → Pickleball YOLO
4. Shot types: Tennis-specific → Pickleball-specific
5. Kitchen zone: New concept (doesn't exist in tennis)

---

## Appendix C: DUPR Rating System

**DUPR**: Dynamic Universal Pickleball Rating

**Scale**: 2.0 (beginner) to 6.0+ (professional)

**Rating Characteristics**:
- **2.0-2.5**: New player, learning rules
- **3.0-3.5**: Recreational player, consistent rallies
- **3.5-4.0**: Intermediate, developing strategy
- **4.0-4.5**: Advanced, competitive tournaments
- **4.5-5.0**: Expert, regional competitors
- **5.0+**: Professional/semi-professional

**Usage in Analysis**:
- **Input**: User optionally provides their DUPR + opponent DUPRs
- **Matchup Analysis**: "Against 4.0 opponents, you won 65% of kitchen rallies"
- **Benchmark Comparison** (Phase 2, requires dataset): "Your avg drive speed (42mph) is typical for 4.0 players"

---

## Appendix D: Development Environment Setup

**Prerequisites**:
- Python 3.8+
- CUDA-capable GPU (recommended for speed)
- 16GB RAM minimum
- 50GB free disk space (for models and videos)

**Dependencies**:
```bash
# Core ML libraries
ultralytics       # YOLO v8
torch             # PyTorch (for ResNet50)
torchvision       # Vision utilities
opencv-python     # Video processing
numpy             # Numerical operations

# Data & Stats
pandas            # DataFrames for statistics
matplotlib        # Chart generation
seaborn           # Enhanced visualizations

# Output Generation
reportlab         # PDF assembly
pillow            # Image processing

# YouTube Upload
google-api-python-client  # YouTube Data API
google-auth               # OAuth authentication

# Utilities
tqdm              # Progress bars
python-dotenv     # Environment variable management
```

**Installation**:
```bash
# Create virtual environment
python -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate

# Install dependencies
pip install ultralytics torch torchvision opencv-python pandas matplotlib seaborn reportlab pillow google-api-python-client google-auth tqdm python-dotenv
```

---

## Appendix E: Sample Video Requirements

**Recommended Setup for Best Results**:
- **Camera position**: Elevated, centered, full court view
- **Resolution**: 1080p or higher
- **Frame rate**: 24 fps minimum, 30 fps ideal
- **Lighting**: Outdoor daylight or well-lit indoor court
- **Stability**: Tripod-mounted (avoid handheld shake)
- **Duration**: 5-60 minutes
- **Format**: .mp4 or .avi

**Common Issues to Avoid**:
- Partial court view (cuts off kitchen or baseline)
- Players wearing similar colored clothing (makes tracking harder)
- Extreme backlighting (sun behind court)
- Low resolution <720p (ball too small to detect)

---

## Appendix F: Future Feature Roadmap

**Phase 2 (Month 2-3)**:
- [ ] Advanced shot detection (spin, ATP, resets)
- [ ] "Good/bad" shot classification with criteria
- [ ] Player name/DUPR assignment UI
- [ ] Historical tracking database
- [ ] Highlight reel auto-generation
- [ ] Drill video analysis (partial court support)

**Phase 3 (Month 4-6)**:
- [ ] Web upload interface
- [ ] Real-time processing (<30 min for 30-min video)
- [ ] Multi-video comparison dashboard
- [ ] Coaching insights engine
- [ ] Tactical recommendations
- [ ] Monetization implementation (tiers)

**Phase 4 (Month 7-12)**:
- [ ] Mobile app (iOS/Android)
- [ ] Live game analysis (stream from phone)
- [ ] Social features (share to social media)
- [ ] Tournament mode (bracket tracking)
- [ ] Club management tools
- [ ] API for third-party integrations

---

# Conclusion

This PRD defines a comprehensive AI-powered pickleball video analysis system with a clear 1-month MVP timeline. The system leverages existing computer vision models (YOLO, ResNet50) and adapts proven tennis analysis patterns to the pickleball domain.

**Key Success Factors**:
1. **Realistic Scope**: MVP focuses on core detection and basic stats, defers advanced features
2. **Proven Technology**: Uses well-established models and reference code
3. **Clear Validation**: Each week has measurable deliverables and validation criteria
4. **Risk Mitigation**: Technical challenges identified with concrete mitigation plans
5. **User Value**: Delivers immediate value (annotated video + stats) without complex UX

**Next Steps**:
1. Approve this PRD or request modifications
2. Create implementation PRP using `/prp-base-create` based on Week 1 tasks
3. Set up development environment
4. Begin Week 1: Foundation & Setup

**Timeline Reality Check**:
The 1-month timeline is **extremely aggressive** for an entry-level Python/ML developer. A more realistic timeline would be:
- **2 months**: If you dedicate 40+ hours/week and have strong software engineering fundamentals
- **3 months**: If working part-time (20 hours/week) or learning Python/ML simultaneously
- **6 months**: If completely new to Python and ML, realistic for high-quality production system

**Recommendation**: Treat the 1-month plan as a "sprint" to prove feasibility, then extend to 2-3 months for a polished MVP.

---

**Document Version**: 1.0
**Created**: 2025-10-02
**Author**: Product Requirements (Based on User Interview)
**Status**: Draft - Awaiting Approval
