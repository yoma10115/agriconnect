# Figma Implementation Guide - Entity Relationship Diagram (ERD)

## Overview
This guide provides step-by-step instructions to recreate the AgriConnect ERD in Figma with professional styling matching enterprise standards.

## Design Specifications

### Color Palette
- **Entity Boxes**: #FDB913 (Gold/Orange)
- **Attributes**: #C5E1A5 (Light Green) 
- **Primary Keys**: #FF6B6B (Red accent)
- **Foreign Keys**: #4ECDC4 (Teal)
- **Relationship Diamonds**: #FFD93D (Yellow)
- **Connector Lines**: #2C3E50 (Dark Gray)
- **Background**: #1A1A2E (Dark Blue)
- **Text**: #FFFFFF (White)

### Typography
- **Entity Names**: Roboto Bold, 16px, White
- **Attribute Names**: Roboto Regular, 12px, Black
- **Relationship Labels**: Roboto Medium, 11px, White
- **Cardinality Labels**: Roboto Bold, 10px, Red

### Components to Create

#### 1. Entity Box Component (Reusable)
**Dimensions**: 140px width × 100px height
**Properties**:
- Rectangle with 4px rounded corners
- Fill: #FDB913
- Stroke: #E8A008, 2px
- Shadow: 0px 4px 12px rgba(0,0,0,0.3)

**Contains**:
- Entity name text (centered, bold)
- Attributes list below (left-aligned)
- Primary Key indicator: PK_ prefix with red color

#### 2. Attribute Oval Component (Reusable)
**Dimensions**: 80px width × 35px height
**Properties**:
- Ellipse shape
- Fill: #C5E1A5
- Stroke: #9BC34A, 1.5px
- Text: Attribute name, centered

#### 3. Relationship Diamond Component (Reusable)
**Dimensions**: 70px × 70px
**Properties**:
- Diamond/rotated square shape
- Fill: #FFD93D
- Stroke: #F4C430, 2px
- Text: Relationship type, centered

#### 4. Connector Lines (Relationship Lines)
**Properties**:
- Stroke: #2C3E50, 2px
- Dashed for optional relationships
- Solid for mandatory relationships
- Line ending: Crow's foot notation

### Cardinality Notation (Crow's Foot)
```
1:1 Relationship = One line to one line
1:N Relationship = One line to crow's foot (three lines)
M:N Relationship = Crow's foot to crow's foot
```

## 13 Entities to Include

### 1. USERS Entity
```
Entity Name: USERS
PK: user_id
Attributes:
- username
- email
- password
- full_name
- location
- farm_size_hectares
- phone_number
- role
- user_type
- is_active
- created_at
```

### 2. RICE_DISEASES Entity
```
Entity Name: RICE_DISEASES
PK: disease_id
Attributes:
- disease_name
- description
- symptoms
- treatment
- prevention
- severity_level
- created_at
```

### 3. DISEASE_ANALYSES Entity
```
Entity Name: DISEASE_ANALYSES
PK: analysis_id
FK: user_id
FK: disease_id
Attributes:
- image_filename
- image_path
- confidence_score
- detected_disease
- analysis_date
- recommendations
- status
- notes
```

### 4. TRAINING_IMAGES Entity
```
Entity Name: TRAINING_IMAGES
PK: training_image_id
FK: user_id
FK: disease_id
Attributes:
- image_filename
- image_path
- upload_date
- image_size_kb
- image_resolution
- quality_score
- is_verified
- verification_notes
- description (NEW)
```

### 5. MODEL_PERFORMANCE Entity
```
Entity Name: MODEL_PERFORMANCE
PK: performance_id
Attributes:
- model_version
- total_images_trained
- accuracy_percentage
- precision_score
- recall_score
- f1_score
- training_date
- epochs_completed
- training_time_hours
- status
```

### 6. CHAT_HISTORY Entity
```
Entity Name: CHAT_HISTORY
PK: chat_id
FK: user_id
Attributes:
- message_text
- response_text
- intent
- message_date
- is_helpful
```

### 7. FARMER_RECORDS Entity
```
Entity Name: FARMER_RECORDS
PK: record_id
FK: user_id
Attributes:
- field_name
- rice_variety
- planting_date
- expected_harvest_date
- field_area_hectares
- soil_type
- water_source
- last_analysis_date
- total_analyses_count
- status
```

### 8. TREATMENT_RECOMMENDATIONS Entity
```
Entity Name: TREATMENT_RECOMMENDATIONS
PK: recommendation_id
FK: disease_id
Attributes:
- treatment_name
- active_ingredient
- dosage
- application_method
- application_frequency
- cost_per_application
- effectiveness_percentage
- waiting_period_days
```

### 9. CHATBOT_TRAINING Entity
```
Entity Name: CHATBOT_TRAINING
PK: training_id
FK: created_by (references users.user_id)
Attributes:
- question
- answer
- keywords
- category
- created_at
- updated_at
```

### 10. CHATBOT_INTERACTIONS Entity
```
Entity Name: CHATBOT_INTERACTIONS
PK: interaction_id
FK: user_id
FK: training_id
Attributes:
- user_question
- bot_response
- response_type
- interaction_date
- user_satisfaction
```

### 11. ADMIN_MANAGEMENT_LOGS Entity
```
Entity Name: ADMIN_MANAGEMENT_LOGS
PK: id
FK: admin_id (references users.user_id)
FK: target_user_id (references users.user_id)
Attributes:
- action_type
- action_details
- created_at
```

### 12. ADMIN_ACTIONS Entity
```
Entity Name: ADMIN_ACTIONS
PK: id
FK: admin_id (references users.user_id)
FK: user_affected_id (references users.user_id)
Attributes:
- action
- description
- timestamp
```

### 13. SYSTEM_METRICS Entity
```
Entity Name: SYSTEM_METRICS
PK: id
Attributes:
- total_analyses
- average_accuracy
- active_models
- training_data_points
- total_users
- total_admins
- recorded_at
```

## Relationships to Draw

### 1:N Relationships (One-to-Many)
1. USERS → DISEASE_ANALYSES (One user can have many analyses)
2. USERS → TRAINING_IMAGES (One user can upload many training images)
3. USERS → CHAT_HISTORY (One user has many chat messages)
4. USERS → FARMER_RECORDS (One user has many field records)
5. USERS → ADMIN_MANAGEMENT_LOGS (Admins perform many actions)
6. USERS → ADMIN_ACTIONS (One admin performs many actions)
7. USERS → CHATBOT_TRAINING (Admin creates many training data)
8. RICE_DISEASES → DISEASE_ANALYSES (One disease has many analyses)
9. RICE_DISEASES → TRAINING_IMAGES (One disease type has many training images)
10. RICE_DISEASES → TREATMENT_RECOMMENDATIONS (One disease has many treatments)
11. CHATBOT_TRAINING → CHATBOT_INTERACTIONS (One training data used in many interactions)

## Step-by-Step Instructions for Figma

### Step 1: Set Up Canvas
1. Create a new Figma file (1400px × 1000px minimum)
2. Set background color to #1A1A2E
3. Create a title: "Entity Relationship Diagram - AgriConnect"
   - Font: Roboto Bold, 28px, #2E86DE
   - Position: Top center

### Step 2: Create Reusable Components
1. Create Entity Box component (use Rectangle tool)
   - Dimensions: 140×100
   - Apply styling as specified
2. Create Attribute Oval component
   - Use Ellipse tool
   - Apply styling as specified
3. Create Relationship Diamond
   - Use Polygon or rotated Rectangle
   - Apply styling as specified

### Step 3: Place Main Entities
1. Arrange 13 entity boxes across the canvas in logical groups:
   - Top row: USERS (center), RICE_DISEASES (right)
   - Second row: DISEASE_ANALYSES, TRAINING_IMAGES
   - Third row: CHAT_HISTORY, FARMER_RECORDS, TREATMENT_RECOMMENDATIONS
   - Bottom: Other entities

2. Add attributes to each entity box using text layers

### Step 4: Draw Relationships
1. Use line tool to connect related entities
2. Add crow's foot notation at each end
3. Add relationship labels on the connecting lines
4. Use dashed lines for optional relationships

### Step 5: Add Legend
- Create a legend box explaining:
  - PK (Primary Key) notation
  - FK (Foreign Key) notation
  - 1:1, 1:N, M:N cardinality symbols
  - Crow's foot notation meaning

## Export for Documentation
- Export as PNG (300 DPI) for research paper
- Export as SVG for web usage
- Keep Figma file as editable version

## Professional Tips
- Use grid/snap to align entities perfectly
- Keep consistent spacing between entities (50-100px)
- Use alignment tools to organize groups
- Add comments explaining complex relationships
- Version control: Save as "ERD_v1", "ERD_v2", etc.
