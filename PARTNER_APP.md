# My Salon Time - Comprehensive Application Documentation

## Table of Contents
1. [Application Overview](#application-overview)
2. [Core Screens](#core-screens)
3. [UI Components](#ui-components)
4. [Navigation Flow](#navigation-flow)
5. [User Roles and Permissions](#user-roles-and-permissions)
6. [Feature Categories](#feature-categories)

---

## Application Overview

**My Salon Time** is a comprehensive salon management application built with Flutter that serves multiple user types including salon owners, staff members, and customers. The application provides different interfaces optimized for various platforms (Mobile Admin, Web, iOS, Website) with responsive design capabilities.

### Key Features
- Multi-platform support (Android, iOS, Web, Website)
- Role-based access control (Admin, Staff, Customer)
- Real-time booking management
- Staff attendance tracking
- Service and inventory management
- Customer communication tools
- Revenue and analytics tracking

---

## User roles and partner app access:

### 1. User

#### These are potential new salon owners or salon customers who logged into the partner app. These users only see terms and conditions screen.

### 2. Staff

**Can Access following screen**
**Screens:**
- Attendance
- Bookings -> only the ones assigned to the staff
- Tickets -> only the ones assigned to the staff

### 3. Admin

**Can Access following screen**
**Screens:**
- Attendance
- Bookings -> All bookings
- Tickets -> All tickets
- Live Clients
- Service Groups
- WhatsApp Booking
- Automatic Cataloging
- Settings

### 4. Super Admin

**Has access to everything in owned salon**
**Additional notes**
- Can make/remove admins and super admins
- Manages staff

## Core Screens

### 1. Authentication Screens

#### Login Screen
**Purpose:** Primary authentication entry point for the application.

**Features:**
- Email/phone and password authentication
- OTP-based login support
- Google OAuth integration
- Firebase authentication
- User registration functionality
- Responsive design for different screen sizes

**User Flow:**
1. User enters credentials (email/phone + password or OTP)
2. System validates credentials
3. Redirects based on user role and salon associations
4. Handles multiple salon scenarios

**Screenshot:** 
<img src="screenshots/login_screen_overview.png" alt="Login Screen Overview" title="Login Screen showing authentication options and responsive design" loading="lazy" width="350">

**Key UI Elements:**
- Logo display
- Email/Phone input field
- Password input field with visibility toggle
- Login/Register toggle button
- OTP input section (when applicable)
- Loading indicators

#### OTP Screen
**Purpose:** Handles OTP verification for passwordless authentication.

**Features:**
- OTP input validation
- Resend OTP functionality
- Timer display for OTP expiry
- Error handling for invalid OTPs

**Screenshot:** 
<img src="screenshots/otp_verification_screen.png" alt="OTP Verification Screen" title="OTP input interface with timer and resend functionality" loading="lazy" width="300">

### 2. Loading and Error Screens

#### Loading Screen
**Purpose:** Initial app loading and authentication state management.

**Features:**
- App initialization
- Token validation
- User authentication check
- Navigation routing based on auth state
- Timeout handling with fallback navigation

**Screenshot:** 
<img src="screenshots/loading_screen.png" alt="Loading Screen" title="Initial app loading with authentication state management" loading="lazy" width="250">

#### Salon Terms and Conditions Screen
**Purpose:** Display legal terms, conditions, and policies that users must acknowledge before using salon services.

**Features:**
- **Comprehensive Legal Documentation:** Complete terms of service, privacy policy, and usage guidelines
- **Service Agreement Terms:** Detailed salon service policies, cancellation rules, and payment terms
- **Data Privacy Information:** How customer data is collected, stored, and used in compliance with privacy regulations
- **User Consent Management:** Clear acceptance mechanisms with scrollable content and mandatory acknowledgment
- **Version Control:** Track terms updates and ensure users acknowledge latest versions
- **Multi-language Support:** Terms available in different languages based on user preferences
- **Accessibility Compliance:** Screen reader compatible and accessible design
- **Legal Compliance:** GDPR, CCPA, and local regulation compliance features

**Key Sections:**
- **Service Terms:** Booking policies, service delivery terms, quality guarantees
- **Payment Terms:** Pricing, refund policies, payment method acceptance
- **Privacy Policy:** Data collection practices, third-party integrations, user rights
- **Liability and Disclaimers:** Service limitations, liability coverage, user responsibilities
- **Cancellation Policy:** Advance notice requirements, penalty structures, rescheduling rules
- **User Conduct:** Acceptable behavior guidelines, prohibited activities
- **Intellectual Property:** Usage rights, content ownership, trademark information
- **Dispute Resolution:** Complaint procedures, mediation processes, legal jurisdiction

**User Interactions:**
- **Scroll-through Reading:** Full content review with progress tracking
- **Mandatory Acceptance:** Cannot proceed without explicit agreement
- **Selective Agreements:** Separate consent for different policy types (optional marketing, data sharing)
- **Download Options:** PDF export for user records
- **Contact Information:** Legal team contact for questions or clarifications
- **Update Notifications:** Alerts when terms change requiring re-acceptance

**Compliance Features:**
- **Audit Trail:** Record of user acceptances with timestamps
- **Version Tracking:** Maintain history of terms changes
- **Legal Review Integration:** Admin tools for legal team content management
- **Regulatory Updates:** Automatic compliance updates based on jurisdiction changes

**Screenshot:** 
<img src="screenshots/salon_terms_conditions_screen.png" alt="Salon Terms and Conditions" title="Legal terms and privacy policy interface with scrollable content" loading="lazy" width="350">

### 3. Main Management Screens

#### Salon List Screen
**Purpose:** Displays all salons associated with the user and allows salon creation.

**Features:**
- Grid/List view of user's salons
- Salon creation functionality
- Location selection for new salons
- Address input with Google Maps integration
- Search and filter capabilities

**User Access:** Users with multiple salons or salon creation privileges

**Screenshot:** 
<img src="screenshots/salon_list_overview.png" alt="Salon List Overview" title="Grid view of user salons with creation and location selection features" loading="lazy" width="400">

**Key Components:**
- Salon cards with basic information
- "Create New Salon" button
- Location picker integration
- Address selection modal

#### Salon Management Screen
**Purpose:** Central hub for salon operations and management.

**Features:**
- **Responsive Design:** Tablet and phone layouts
- **Service Management:** Service groups, categories, and individual services
- **Staff Operations:** Staff scheduling, attendance, and management
- **Booking Management:** View and manage appointments
- **Media Management:** Wallpapers and promotional content
- **Analytics Dashboard:** Revenue, customer insights, and performance metrics
- **Settings:** Salon configuration and preferences

**User Access:** Salon admins and staff members

**Screenshots:** 
<div style="display: flex; gap: 10px; flex-wrap: wrap;">
  <img src="screenshots/salon_management_dashboard.png" alt="Salon Management Dashboard - Main View" title="Main dashboard with service management and analytics" loading="lazy" width="400">
  <img src="screenshots/salon_management_dashboard_1.png" alt="Salon Management Dashboard - Extended View" title="Extended dashboard showing additional management features" loading="lazy" width="400">
</div>

**Layout Sections:**
1. **Header:** Salon information, rating, location
2. **Quick Actions Grid:** Responsive grid of management functions
3. **Service Groups Section:** Paginated service management
4. **Analytics Strip:** Key performance indicators

**Action Categories:**

*Daily Operations:*
- Attendance management
- Booking overview
- Ticket handling
- Walk-in management

*People Management:*
- Staff management
- Service groups
- Customer database

*Communication & Marketing:*
- Advertisement management
- Wallpaper management
- WhatsApp integration
- Workflow automation

*Finance & Analytics:*
- Revenue tracking
- Credit recharge
- Discount management

### 4. Booking Management

#### Salon Management Booking Screen
**Purpose:** Comprehensive booking and appointment management interface.

**Features:**
- **Calendar View:** Visual calendar with appointment blocks
- **List View:** Detailed appointment listings
- **Date Selection:** Navigate between different dates
- **Staff Filtering:** View appointments by specific staff members
- **Walk-in Management:** Handle unscheduled customers
- **Real-time Updates:** Live booking status changes

**Screenshots:** 
<div style="display: flex; gap: 10px; flex-wrap: wrap;">
  <img src="screenshots/booking_management_calendar.png" alt="Booking Calendar View" title="Visual calendar with appointment blocks and date navigation" loading="lazy" width="350">
  <img src="screenshots/booking_management_list.png" alt="Booking List View" title="Detailed appointment listings with staff filtering" loading="lazy" width="350">
</div>

**Key Sections:**
1. **Date Picker:** Navigate to specific dates
2. **View Toggle:** Switch between calendar and list views
3. **Staff Selection:** Filter by staff members
4. **Appointment Cards:** Detailed booking information
5. **Action Buttons:** Reschedule, cancel, complete

#### Booking Screen
**Purpose:** Individual booking details and service management.

**Features:**
- Service-staff-schedule combinations
- Booking modification capabilities
- Payment status tracking
- Customer information display
- Service completion tracking

**Screenshot:** 
<img src="screenshots/individual_booking_detail.png" alt="Individual Booking Detail" title="Service-staff-schedule combinations with payment status tracking" loading="lazy" width="350">

#### Add Walk-in Screen
**Purpose:** Quick entry for walk-in customers without prior appointments.

**Features:**
- Customer information capture
- Service selection
- Staff assignment
- Immediate booking creation
- Payment processing

**Screenshot:** 
<img src="screenshots/walkin_customer_form.png" alt="Walk-in Customer Form" title="Quick entry interface for walk-in customers with service selection" loading="lazy" width="350">

### 5. Staff Management

#### Staff List Screen
**Purpose:** Manage salon staff members and their permissions.

**Features:**
- **Active Staff Display:** Current working staff members
- **Disabled Staff Section:** Archived or inactive staff
- **Staff Addition:** Add new users as staff members
- **Role Assignment:** Set staff permissions and roles
- **Status Management:** Enable/disable staff access
- **Bulk Operations:** Mass staff management actions

**Screenshot:** 
<img src="screenshots/staff_list_overview.png" alt="Staff List Overview" title="Active and disabled staff management with role assignment" loading="lazy" width="400">

**Staff Categories:**
- Active Staff
- Disabled/Archived Staff
- Pending Invitations

#### Staff Attendance Screens

##### Staff Attendance List Screen
**Purpose:** Monitor and manage staff attendance records.

**Features:**
- Daily attendance overview
- Historical attendance data
- Excel export functionality
- Attendance status indicators
- Late arrival tracking

**Screenshot:** 
<img src="screenshots/staff_attendance_list.png" alt="Staff Attendance List" title="Daily attendance overview with Excel export and late arrival tracking" loading="lazy" width="400">

##### Staff Attendance Status Screen
**Purpose:** Real-time attendance monitoring and reporting.

**Features:**
- Current day attendance status
- Check-in/check-out times
- Location-based attendance verification
- Attendance reports and analytics

**Screenshot:** 
<img src="screenshots/attendance_status_dashboard.png" alt="Attendance Status Dashboard" title="Real-time attendance monitoring with check-in/out times" loading="lazy" width="400">

#### Generate QR Screen
**Purpose:** Generate QR codes for staff attendance tracking.

**Features:**
- Staff-specific QR code generation
- Location verification
- Time-based QR codes
- Attendance logging integration

**Screenshot:** 
<img src="screenshots/qr_code_generator.png" alt="QR Code Generator" title="Staff-specific QR codes for attendance tracking" loading="lazy" width="280">

#### Bulk Staff Upload Screen
**Purpose:** Mass import of staff members via file upload.

**Features:**
- CSV/Excel file import
- Data validation
- Bulk staff creation
- Error reporting for invalid entries
- Preview before import

**Screenshot:** 
<img src="screenshots/bulk_staff_upload.png" alt="Bulk Staff Upload" title="Mass import interface with CSV/Excel validation" loading="lazy" width="400">

### 6. Service Management

#### Service Groups Screen
**Purpose:** Organize services into logical groups for better management.

**Features:**
- Service group creation and editing
- Drag-and-drop organization
- Group-based pricing
- Service categorization
- Media attachment for groups

**Screenshot:** 
<img src="screenshots/service_groups_management.png" alt="Service Groups Management" title="Drag-and-drop service organization with group-based pricing" loading="lazy" width="400">

### 7. Customer Management

#### All Clients Screen
**Purpose:** Comprehensive customer database and relationship management.

**Features:**
- **Customer Profiles:** Detailed customer information
- **Visit History:** Track customer appointments and services
- **Spending Analytics:** Customer lifetime value and spending patterns
- **Communication Tools:** Send messages and notifications
- **Filtering and Search:** Advanced customer discovery
- **Export Capabilities:** Customer data export

**Screenshot:** 
<img src="screenshots/client_database_overview.png" alt="Client Database Overview" title="Comprehensive customer profiles with visit history and spending analytics" loading="lazy" width="450">

**Customer Information Displayed:**
- Contact details
- Visit frequency
- Total spending
- Preferred services
- Staff preferences
- Communication preferences

#### Client Details Screen
**Purpose:** Detailed view of individual customer profiles.

**Features:**
- Complete customer profile
- Appointment history
- Service preferences
- Communication log
- Loyalty program status
- Custom notes and tags

**Screenshot:** 
<img src="screenshots/client_detail_view.png" alt="Client Detail View" title="Individual customer profile with appointment history and preferences" loading="lazy" width="400">

#### Client Search Screen
**Purpose:** Search and discover users in the system.

**Features:**
- Advanced search filters
- User discovery
- Contact information display

**Screenshot:** 
<img src="screenshots/user_search_interface.png" alt="User Search Interface" title="Advanced search filters for user discovery" loading="lazy" width="350">

### 8. Communication and Marketing

#### Conversation Dashboard Screen
**Purpose:** Centralized communication management hub providing comprehensive oversight of all customer interactions across multiple channels.

**Core Features:**
- **Unified Inbox:** All customer communications in one centralized location
- **Real-time Monitoring:** Live conversation updates and notifications
- **Advanced Analytics:** Comprehensive communication performance metrics
- **AI-powered Insights:** Automated conversation analysis and recommendations
- **Multi-channel Integration:** WhatsApp, SMS, Email, Phone, In-person tracking
- **Automated Response System:** Smart reply suggestions and chatbot integration
- **Sentiment Monitoring:** Real-time emotion detection and customer satisfaction tracking
- **Performance Dashboards:** Team productivity and response time analytics

**Filter and Search Capabilities:**

*Basic Filters:*
- **User Identification:** Filter by Client ID, Phone Number, Email, Name
- **Communication Channel:** WhatsApp, SMS, Email, Phone Call, In-person, Social Media
- **Conversation Status:** Active, Resolved, Pending Response, Escalated, Archived
- **Date Range:** Custom date ranges for conversation analysis
- **Staff Assignment:** Filter by specific team members handling conversations

*Advanced Filters:*
- **Conversation Initiator:** Client-initiated, Salon-initiated, System-generated, Marketing campaigns
- **Category Classification:** 
  - Booking (New, Modification, Cancellation, Rescheduling)
  - Complaints (Service quality, Staff behavior, Pricing, Wait time)
  - Inquiries (Service information, Pricing, Availability, Location)
  - Support (Technical issues, Account problems, Payment issues)
  - Feedback (Reviews, Suggestions, Testimonials, Referrals)
  - Marketing (Promotions, Offers, Events, Loyalty program)
- **Priority Level:** High, Medium, Low, Urgent
- **Resolution Status:** Resolved, Unresolved, Pending, Follow-up required
- **Customer Type:** New customer, Returning customer, VIP, Loyalty member

*Sentiment and Engagement Filters:*
- **Sentiment Analysis:** Positive, Neutral, Negative, Mixed emotions
- **Engagement Level:** High engagement, Medium engagement, Low engagement
- **Response Time:** Within SLA, Delayed response, Overdue
- **Conversation Length:** Quick resolution, Extended discussion, Complex issue
- **Follow-up Required:** Yes/No, Scheduled, Completed

**Analytics and Insights Dashboard:**

*Real-time Metrics:*
- Active conversations count
- Average response time (per channel, per staff member)
- Customer satisfaction scores (real-time updates)
- Unresolved conversation alerts
- Peak communication hours analysis

*Performance Analytics:*
- **Response Time Analysis:** Average, median, 90th percentile response times
- **Resolution Rate:** Percentage of conversations resolved on first contact
- **Channel Effectiveness:** Performance comparison across communication channels
- **Staff Performance:** Individual team member productivity metrics
- **Customer Satisfaction Trends:** Weekly, monthly satisfaction score trends

*Business Intelligence:*
- **Conversation Volume Trends:** Peak hours, seasonal patterns, growth rates
- **Issue Category Analysis:** Most common customer concerns and their resolution rates
- **Channel Preference Analysis:** Customer communication channel preferences by demographics
- **Revenue Impact Tracking:** Conversations leading to bookings or upsells
- **Customer Journey Mapping:** Communication touchpoints throughout customer lifecycle

**Advanced Communication Features:**

*AI-Powered Assistance:*
- **Smart Reply Suggestions:** Context-aware response recommendations
- **Language Detection:** Automatic language identification for multilingual support
- **Conversation Summarization:** AI-generated conversation summaries for quick review
- **Escalation Triggers:** Automatic escalation based on sentiment or keywords
- **Intent Recognition:** Automatic categorization of customer intents and needs

*Automation Capabilities:*
- **Auto-responses:** Immediate acknowledgment messages with customizable templates
- **Conversation Routing:** Intelligent assignment based on expertise and availability
- **Follow-up Scheduling:** Automated follow-up reminders and scheduling
- **Integration Triggers:** Automatic actions based on conversation outcomes
- **Chatbot Integration:** Seamless handoff between bot and human agents

**Screenshots:** 
<div style="display: grid; grid-template-columns: 1fr 1fr; gap: 15px; margin: 20px 0;">
  <img src="screenshots/conversation_dashboard_overview.png" alt="Conversation Dashboard Overview" title="Unified inbox with real-time monitoring and AI-powered insights" loading="lazy" style="max-width: 75%; height: auto;">
  <img src="screenshots/conversation_filter_interface.png" alt="Conversation Filter Interface" title="Advanced filtering with sentiment analysis and engagement metrics" loading="lazy" style="max-width: 75%; height: auto;">
</div>

#### Conversation Insights Screen
**Purpose:** Advanced analytics and business intelligence platform for communication performance analysis.

**Core Analytics Features:**

*Performance Metrics Dashboard:*
- **Response Time Analytics:** Real-time and historical response time tracking
- **Resolution Rate Analysis:** First contact resolution percentages and trends
- **Customer Satisfaction Metrics:** CSAT scores, NPS tracking, sentiment trends
- **Channel Performance Comparison:** Effectiveness analysis across communication channels
- **Staff Performance Analytics:** Individual and team productivity measurements
- **Peak Hours Analysis:** Communication volume patterns and staffing optimization

*Business Intelligence Reports:*
- **Revenue Impact Analysis:** Conversations leading to bookings and revenue generation
- **Customer Journey Analytics:** Communication touchpoints throughout customer lifecycle
- **Retention Correlation:** Communication frequency impact on customer retention
- **Upselling Opportunities:** Identification of cross-sell and upsell conversation patterns
- **Cost Per Conversation:** ROI analysis of communication channel investments

*Predictive Analytics:*
- **Customer Churn Prediction:** Early warning signals from communication patterns
- **Demand Forecasting:** Communication volume predictions for resource planning
- **Sentiment Trend Prediction:** Early detection of customer satisfaction changes
- **Optimal Response Time Modeling:** Data-driven SLA recommendations
- **Staff Workload Predictions:** Capacity planning based on historical patterns

**Advanced Reporting Capabilities:**

*Custom Report Builder:*
- Drag-and-drop report creation interface
- Custom date range selections
- Multi-dimensional data analysis
- Export capabilities (PDF, Excel, CSV)
- Automated report scheduling and delivery

*Visualization Tools:*
- Interactive charts and graphs
- Heat maps for communication patterns
- Trend lines and forecasting visuals
- Geographic distribution maps
- Real-time dashboard widgets

**Conversation Intelligence Features:**

*AI-Powered Analysis:*
- **Topic Modeling:** Automatic identification of conversation themes
- **Keyword Analysis:** Trending topics and frequently discussed issues
- **Emotion Detection:** Advanced sentiment analysis beyond positive/negative
- **Intent Classification:** Automated categorization of customer intentions
- **Conversation Flow Analysis:** Optimal conversation path identification

*Quality Insights:*
- **Communication Quality Scoring:** Automated assessment of interaction quality
- **Best Practice Identification:** Successful conversation pattern recognition
- **Training Opportunity Detection:** Skills gaps identified through conversation analysis
- **Customer Effort Score:** Analysis of customer effort required for issue resolution
- **Escalation Pattern Analysis:** Identification of factors leading to escalations

**Screenshots:** 
<details>
<summary>📊 View Conversation Analytics Screenshots</summary>
<div style="display: flex; flex-direction: column; gap: 15px; margin: 15px 0;">
  <img src="screenshots/conversation_insights_analytics.png" alt="Conversation Insights Analytics" title="Advanced analytics with performance metrics and business intelligence" loading="lazy" style="max-width: 100%;">
  <img src="screenshots/conversation_performance_metrics.png" alt="Conversation Performance Metrics" title="Response time analysis and workflow effectiveness tracking" loading="lazy" style="max-width: 100%;">
</div>
</details>

#### Conversation Screen
**Purpose:** Individual conversation thread management.

**Features:**
- Message history display
- Real-time messaging
- Media sharing capabilities
- Quick response templates
- Conversation insights
- Action logging

**Screenshot:** 
<img src="screenshots/individual_conversation.png" alt="Individual Conversation" title="Real-time messaging with media sharing and quick templates" loading="lazy" width="350">

#### Message Templates List Screen
**Purpose:** Manage reusable message templates for common communications.

**Features:**
- Template creation and editing
- Category-based organization
- Variable placeholders
- Multi-language support
- Usage analytics

**Screenshots:** 
<div style="display: flex; gap: 10px; flex-wrap: wrap;">
  <img src="screenshots/message_templates.png" alt="Message Templates List" title="Template library with category organization" loading="lazy" width="300">
  <img src="screenshots/individual_message_template.png" alt="Message Template Editor" title="Template creation with variable placeholders" loading="lazy" width="300">
</div>

#### Follow-up Management

##### Send Follow-up Screen
**Purpose:** Schedule and send follow-up communications to customers.

**Features:**
- Customer selection
- Message customization
- Scheduling options
- Channel selection
- Template integration

**Screenshot:** 
<img src="screenshots/followup_composer.png" alt="Follow-up Composer" title="Schedule and send follow-up communications with channel selection" loading="lazy" width="350">

##### Follow-up Message Log Screen
**Purpose:** Track and analyze follow-up message effectiveness.

**Features:**
- Message delivery status
- Response tracking
- Effectiveness analytics
- Resend capabilities
- Delivery reports

**Screenshot:** 
<img src="screenshots/followup_log.png" alt="Follow-up Message Log" title="Track delivery status and effectiveness analytics" loading="lazy" width="400">

### 9. Marketing and Promotions

#### Advertisement Management Screen
**Purpose:** Create and manage promotional campaigns and advertisements.

**Features:**
- Campaign creation
- Target audience selection
- Budget management
- Performance analytics
- Multi-platform publishing
- A/B testing capabilities

**Screenshot:** 
<img src="screenshots/advertisement_dashboard.png" alt="Advertisement Dashboard" title="Campaign creation and performance analytics with A/B testing" loading="lazy" width="450">

#### Wallpaper Management Screen
**Purpose:** Manage visual content and promotional images for the salon.

**Features:**
- **Image Upload:** Support for high-quality images
- **Video Upload:** Video content management
- **Image Cropping:** Built-in image editing tools
- **Display Toggle:** Control which images are shown to customers
- **Responsive Grid:** Adaptive layout for different screen sizes
- **Media Organization:** Tag and categorize visual content

**Screenshot:** 
<img src="screenshots/wallpaper_gallery.png" alt="Wallpaper Gallery" title="Visual content management with responsive grid and display toggles" loading="lazy" width="450">

**Media Management:**
- Image resizing and optimization
- Video format support
- Display/hide toggle for each media
- Bulk operations

### 10. Financial Management

#### Salon Discounts Screen
**Purpose:** Create and manage discount offers and promotional pricing.

**Features:**
- Discount creation
- Validity period settings
- Usage limits
- Customer eligibility rules
- Performance tracking
- Automatic application rules

**Screenshots:** 
<div style="display: flex; gap: 10px; flex-wrap: wrap;">
  <img src="screenshots/discount_management.png" alt="Discount Management Dashboard" title="Promotional offers with performance tracking" loading="lazy" width="350">
  <img src="screenshots/discount_form.png" alt="Discount Creation Form" title="Discount setup with eligibility rules and validity periods" loading="lazy" width="350">
</div>

#### Recharge Credit Screen
**Purpose:** Manage salon credits and payment processing.

**Features:**
- Credit balance display
- Recharge options
- Payment method selection
- Transaction history
- Usage analytics
- Auto-recharge settings

**Screenshot:** 
<img src="screenshots/credit_recharge.png" alt="Credit Recharge Interface" title="Salon credits management with payment methods and auto-recharge" loading="lazy" width="350">

### 11. Workflow and Automation

#### Workflow Management Screen
**Purpose:** Create and manage automated business processes to streamline salon operations.

**Features:**
- **Workflow Dashboard:** Overview of all active and inactive workflows
- **Performance Analytics:** Execution statistics, success rates, and efficiency metrics
- **Template Library:** Pre-built workflow templates for common salon operations
- **Workflow Categories:** Organization by business function (booking, marketing, customer service)
- **Status Management:** Enable/disable workflows, pause execution
- **Version Control:** Track workflow changes and rollback capabilities
- **Integration Hub:** Connect with external services (SMS, email, payment gateways)
- **Execution Logs:** Detailed audit trail of workflow runs
- **Error Handling:** Automatic error detection and notification system
- **Bulk Operations:** Mass workflow management actions

**Workflow Categories:**
- **Customer Engagement:** Welcome sequences, follow-ups, loyalty programs
- **Booking Operations:** Confirmation messages, reminders, rescheduling
- **Staff Management:** Shift notifications, attendance tracking, performance alerts
- **Marketing Automation:** Promotional campaigns, birthday offers, seasonal promotions
- **Quality Assurance:** Service feedback collection, review requests
- **Financial Operations:** Payment reminders, invoice generation, loyalty point updates

**Key Metrics Displayed:**
- Total active workflows
- Execution success rate
- Average processing time
- Customer engagement rates
- Revenue impact from automated workflows

**Screenshot:** 
<img src="screenshots/workflow_management_dashboard.png" alt="Workflow Management Dashboard" title="Automated business processes with performance analytics and template library" loading="lazy" width="450">

#### Workflow Creation Screen
**Purpose:** Visual workflow builder interface for creating sophisticated automated business processes.

**Core Features:**
- **Visual Workflow Designer:** Drag-and-drop canvas with flowchart-style workflow building
- **Trigger Configuration:** Define when workflows should execute
- **Action Library:** Comprehensive set of pre-built actions and integrations
- **Conditional Logic:** If-then-else branching with complex condition support
- **Multi-path Workflows:** Parallel execution paths and convergence points
- **Variable Management:** Dynamic data passing between workflow steps
- **Testing Environment:** Sandbox mode for workflow validation before deployment
- **Template Creation:** Save custom workflows as reusable templates
- **Import/Export:** Share workflows between salons or backup configurations

**Trigger Types:**
- **Time-based:** Schedule workflows for specific times/dates
- **Event-driven:** Customer actions (booking, cancellation, check-in)
- **Data-driven:** Customer behavior patterns, spending thresholds
- **External:** API webhooks, third-party system events
- **Manual:** Staff-initiated workflows for specific situations

**Available Actions:**

*Communication Actions:*
- Send SMS/WhatsApp messages
- Email notifications with templates
- Push notifications to mobile apps
- Voice call automation
- Social media posting

*Business Process Actions:*
- Create/update bookings
- Generate invoices and receipts
- Update customer profiles
- Assign staff members
- Block/unblock time slots
- Apply discounts or promotions

*Data Management Actions:*
- Log customer interactions
- Update loyalty points
- Create follow-up tasks
- Generate reports
- Sync with external systems

*Quality Assurance Actions:*
- Send feedback surveys
- Request online reviews
- Schedule follow-up calls
- Create service quality checkpoints

**Conditional Logic Features:**
- **Customer Segmentation:** Filter by demographics, behavior, spending patterns
- **Service-based Conditions:** Trigger different flows based on service types
- **Time Conditions:** Business hours, holidays, special events
- **Staff Availability:** Route actions based on staff schedules
- **Performance Conditions:** Customer satisfaction scores, review ratings

**Workflow Canvas Interface:**
- **Start Node:** Workflow entry point with trigger configuration
- **Action Nodes:** Individual workflow steps with configuration panels
- **Decision Nodes:** Conditional branching points with multiple outcomes
- **Delay Nodes:** Time-based waiting periods in workflow execution
- **End Nodes:** Workflow completion points with success/failure status
- **Connector Lines:** Visual flow indicators with condition labels

**Testing and Validation:**
- **Dry Run Mode:** Execute workflows without affecting live data
- **Step-by-step Debugging:** Monitor workflow execution in real-time
- **Validation Checks:** Automatic detection of configuration errors
- **Performance Testing:** Load testing for high-volume workflows
- **A/B Testing:** Compare different workflow versions for effectiveness

**Template Management:**
- **Pre-built Templates:** Common salon workflows ready for customization
- **Custom Template Creation:** Save frequently used workflow patterns
- **Template Sharing:** Exchange workflows with other salon locations
- **Version Control:** Track template modifications and updates

**Integration Capabilities:**
- **CRM Systems:** Customer relationship management platforms
- **Payment Gateways:** Automated payment processing and reminders
- **Calendar Systems:** Google Calendar, Outlook integration
- **Marketing Platforms:** Email marketing, social media automation
- **Analytics Tools:** Data export to business intelligence platforms
- **Communication Channels:** SMS providers, WhatsApp Business API

**Screenshots:** 
<div style="display: flex; gap: 10px; flex-wrap: wrap;">
  <img src="screenshots/workflow_visual_builder.png" alt="Workflow Visual Builder" title="Drag-and-drop canvas with flowchart-style workflow building" loading="lazy" width="400">
  <img src="screenshots/workflow_step_builder.png" alt="Workflow Action Library" title="Comprehensive set of pre-built actions and integrations" loading="lazy" width="350">
</div>

#### Create Stage Action Screen
**Purpose:** Define individual actions within workflows.

**Features:**
- Action type selection
- Parameter configuration
- Condition settings
- Testing interface
- Integration options

#### Stage Actions List Screen
**Purpose:** Manage and organize workflow actions.

**Features:**
- Action library
- Category organization
- Usage statistics
- Edit capabilities
- Sharing options

### 12. Configuration and Settings

#### Salon Config Screen
**Purpose:** Central configuration hub for salon-specific settings.

**Features:**
- **Business Hours:** Operating hours and holiday settings
- **Service Configuration:** Default durations and pricing
- **Notification Settings:** Communication preferences
- **Integration Management:** Third-party service connections
- **Booking Rules:** Advance booking limits and restrictions
- **Staff Permissions:** Role-based access control

**Screenshot:** 
<img src="screenshots/salon_configuration.png" alt="Salon Configuration Hub" title="Business hours, service settings, and integration management" loading="lazy" width="400">

**Configuration Categories:**
- General Settings
- Booking Configuration
- Staff Management
- Communication Settings
- Integration Settings
- Security Settings

### 13. WhatsApp Integration

#### WhatsApp QR Screen
**Purpose:** Generate QR codes for WhatsApp business integration.

**Features:**
- Business WhatsApp QR generation
- Customer scanning instructions
- Integration status display
- Connection analytics

**Features:**
- Token generation
- Expiry management
- Security settings
- Integration testing

**Screenshot:** 
<img src="screenshots/whatsapp_qr_code.png" alt="WhatsApp QR Code Generator" title="Business WhatsApp integration with customer scanning instructions" loading="lazy" width="280">

#### WhatsApp Tenant Screens

##### WhatsApp Tenant List Screen
**Purpose:** Manage multiple WhatsApp business accounts.

**Features:**
- Account listing
- Status monitoring
- Configuration management
- Performance metrics

##### WhatsApp Tenant Form Screen
**Purpose:** Create and configure WhatsApp business accounts.

**Features:**
- Account setup wizard
- Business verification
- API configuration
- Testing tools

### 14. Support and Communication

#### Salon Ticket Inbox
**Purpose:** Customer support ticket management system.

**Features:**
- **Ticket Queue:** Organized support requests
- **Priority Management:** Urgent ticket identification
- **Response Templates:** Quick response tools
- **Escalation Rules:** Automatic escalation for complex issues
- **Resolution Tracking:** Monitor ticket resolution times
- **Customer Communication:** Integrated messaging

**Screenshot:** 
<img src="screenshots/support_ticket_inbox.png" alt="Support Ticket Inbox" title="Customer support queue with priority management and response templates" loading="lazy" width="400">

**Ticket Categories:**
- Technical Issues
- Booking Problems
- Payment Disputes
- General Inquiries
- Feature Requests

### 15. Analytics and Reporting

#### Recent Negative Review Screen
**Purpose:** Monitor and respond to negative customer feedback.

**Features:**
- Recent negative review alerts
- Response management
- Sentiment analysis
- Resolution tracking
- Review source integration

### 16. Catalog Management

#### Salon Catalog Screen
**Purpose:** Automated service cataloging and organization.

**Features:**
- Service discovery
- Automatic categorization
- Image recognition for services
- Pricing suggestions
- Competitive analysis

**Screenshot:** 
<img src="screenshots/salon_catalog.png" alt="Salon Catalog Management" title="Automated service cataloging with image recognition and pricing suggestions" loading="lazy" width="400">

### 17. User Profile Management

#### Profile Page
**Purpose:** User account management and personal settings.

**Features:**
- Personal information editing
- Password change
- Notification preferences
- Connected accounts
- Privacy settings
- Data export options

**Screenshot:** 
<img src="screenshots/user_profile.png" alt="User Profile Settings" title="Account management with privacy settings and data export options" loading="lazy" width="350">

---

## UI Components

### Core Components

#### Navigation Components

##### Bottom Bar
**Purpose:** Primary navigation for mobile interfaces.

**Features:**
- Tab-based navigation
- Badge notifications
- Responsive design
- Active state indicators

##### Responsive Navigation
**Purpose:** Adaptive navigation for different screen sizes.

**Features:**
- Breakpoint-based adaptation
- Sidebar navigation for tablets/desktop
- Collapsible menu items
- Touch-friendly design

#### Display Components

##### Avatar Components
- **Avatar with Fallback:** User profile images with default fallbacks
- **Avatar Display:** Enhanced avatar component with editing capabilities

##### Card Components
- **Category Card:** Service category display
- **Service Order Card:** Individual service booking display
- **Walk-in Card:** Walk-in customer information display
- **Staff Attendance Card:** Staff check-in/out status
- **Conversation Insights Card:** Customer communication analytics with performance metrics, sentiment analysis, and response time tracking
- **Address Card:** Location information display

##### Media Components
- **Wallpaper Carousel:** Image slideshow for salon galleries
- **Video Player Widget:** Integrated video playback
- **Image Cropper Modal:** Built-in image editing tools

#### Functional Components

##### Selection and Input
- **Location Picker:** Google Maps integration for address selection
- **Select Address:** Address selection interface
- **Staff Assignment Sheet:** Staff scheduling interface
- **Service Bottom Sheet:** Service selection modal

##### Data Display
- **Staff Grid:** Staff member display grid
- **Insights Strip:** Analytics summary bar
- **Recurring Rule List:** Schedule management
- **Discount Carousel:** Promotional offer display

##### Interactive Elements
- **Blinking Placeholder:** Loading state animation
- **Staff Schedule Button:** Time slot selection
- **Stacked Conversation Insights:** Multi-layered communication analytics overlay with drill-down capabilities for detailed performance analysis

---

## Navigation Flow

### Authentication Flow
```
App Launch → Loading Screen → Authentication Check
├── Not Authenticated → Login Screen → OTP Screen (if needed) → Dashboard
├── Authenticated + Multiple Salons → Salon List Screen
├── Authenticated + Single Salon → Salon Management Screen
└── Authentication Error → Salon Error Screen
```

### User Role-Based Navigation
```
User Login → Role Determination
├── Salon Owner/Admin → Full Management Access
├── Staff Member → Limited Management Access
└── Regular User → Customer Interface
```

### Salon Management Navigation
```
Salon Management Screen (Hub)
├── Daily Operations
│   ├── Booking Management
│   ├── Staff Attendance
│   ├── Walk-in Management
│   └── Support Tickets
├── People Management
│   ├── Staff List
│   ├── Customer Database
│   └── Service Groups
├── Communication
│   ├── Conversation Dashboard
│   ├── Message Templates
│   └── Follow-up Management
├── Marketing
│   ├── Advertisement Management
│   ├── Wallpaper Management
│   └── Discount Management
└── Configuration
    ├── Salon Settings
    ├── Workflow Management
    └── Integration Settings
```

---

## User Roles and Permissions

### Salon Owner/Admin
**Full Access:** All features and screens available
- Create and manage staff
- Access financial data
- Configure salon settings
- Manage all communications
- Access analytics and reports

### Staff Members
**Limited Access:** Based on assigned permissions
- View assigned bookings
- Manage customer interactions
- Access attendance features
- Limited customer data access

### Communication Admin
**Specialized Access:** Customer communication focus
- Full access to conversation dashboard
- Message template management
- Customer database access
- Communication analytics

### Media Approver
**Content Management:** Visual content oversight
- Wallpaper management
- Advertisement approval
- Media content moderation

---

## Feature Categories

### Core Business Operations
1. **Booking Management:** Schedule, modify, and track appointments
2. **Staff Operations:** Attendance, scheduling, and performance tracking
3. **Customer Relations:** Communication, feedback, and loyalty management
4. **Service Management:** Catalog organization and pricing

### Marketing and Growth
1. **Advertisement Management:** Promotional campaign creation and tracking
2. **Customer Communication:** Multi-channel messaging and follow-ups
3. **Discount Management:** Promotional pricing and offers
4. **Analytics and Insights:** Performance metrics and business intelligence

### Operational Efficiency
1. **Workflow Automation:** Process automation and optimization
2. **Staff Management:** Role assignment and performance tracking
3. **Configuration Management:** Business rules and settings
4. **Integration Management:** Third-party service connections

### Customer Experience
1. **Real-time Communication:** Instant messaging and notifications
2. **Personalized Service:** Customer preference tracking
3. **Feedback Management:** Review monitoring and response
4. **Convenience Features:** QR codes, WhatsApp integration

---

## Platform-Specific Features

### Mobile Admin (Primary Interface)
- Touch-optimized interface
- Offline capability
- Push notifications
- Camera integration for media

### Web Interface
- Desktop-optimized layouts
- Keyboard shortcuts
- Extended screen real estate utilization
- Enhanced data entry forms

### iOS Specific
- Native iOS design patterns
- iOS-specific integrations
- Optimized performance for Apple devices

### Website Interface
- Public-facing features
- Customer booking interface
- Salon discovery
- Marketing pages

---

## Technical Architecture

### State Management
- Provider pattern for state management
- Real-time data synchronization
- Offline data caching

### API Integration
- RESTful API architecture
- OAuth2 authentication
- Real-time WebSocket connections
- File upload capabilities

### Data Storage
- Secure local storage
- Cloud data synchronization
- Encrypted sensitive information
- Backup and recovery systems

---

*This documentation serves as a comprehensive guide to the My Salon Time application. Screenshots should be added to the indicated placeholder locations to provide visual context for each screen and feature described.*