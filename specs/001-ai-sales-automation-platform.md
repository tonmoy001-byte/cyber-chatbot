# Spec: AI Customer Support & Sales Automation Platform (V1)

## Status
- [x] Draft
- [x] In Review
- [x] Approved
- [ ] In Progress
- [ ] Complete

## Summary

Build a SaaS platform that automates customer conversations on Facebook Messenger and Instagram for e-commerce businesses. The AI handles product questions, creates orders, and hands off to human agents when needed. Integrates with Shopify and WooCommerce for product/order sync. Includes RBAC, CRM, knowledge base with vector search, and professional helpdesk features.

## Problem

E-commerce businesses spend 70%+ of their time answering repetitive customer questions (product availability, pricing, shipping, order status). This is expensive, slow (24+ hour response times), and doesn't scale. Businesses need 24/7 automated support that actually sells.

## Solution

An AI-powered platform that:
- Connects to Facebook Messenger and Instagram DMs
- Answers product questions using synchronized store data + semantic knowledge base
- Creates draft orders automatically (collects name, phone, address, product, quantity)
- Looks up order status
- Hands off to human agents when AI confidence is low
- Provides a professional dashboard with CRM, conversation management, and analytics

## Requirements

### Must Have (V1)

**Messaging Integration**
- [ ] Facebook Messenger integration (receive/send messages)
- [ ] Instagram DM integration (receive/send messages)
- [ ] Webhook receiver for real-time updates
- [ ] Fallback polling when webhooks unavailable

**AI Engine**
- [ ] AI conversation engine (product questions, pricing, availability, business hours, shipping)
- [ ] AI abstraction layer (interface for OpenAI, Anthropic, Gemini, local models)
- [ ] Vector search using PostgreSQL + pgvector for knowledge base
- [ ] Configurable prompts (global system, workspace, business rules, personality, tone, restricted topics)
- [ ] Confidence scoring with automatic human handoff when < 70%

**E-commerce Integration**
- [ ] Product synchronization (Shopify, WooCommerce, manual)
- [ ] Variant support (color, size, price, stock per variant)
- [ ] Custom fields (JSON) for extra product attributes
- [ ] Order creation via chat (AI collects customer info, creates draft order)
- [ ] Order lookup (customer asks "where is my order?")
- [ ] Inventory sync with stock status updates

**Knowledge Base**
- [ ] FAQ management (editable by business owners)
- [ ] Shipping policy
- [ ] Refund policy
- [ ] Warranty policy
- [ ] Business hours
- [ ] Payment methods
- [ ] Store location and contact details
- [ ] Semantic search for relevant answers

**Conversation Management**
- [ ] Human takeover (agent clicks "Take Over", AI stops, human responds)
- [ ] Emergency stop (workspace-level AI on/off switch)
- [ ] Conversation assignment (Unassigned, Assigned to Agent, Assigned to Team, Waiting for Customer, Waiting for Internal Review, Closed)
- [ ] Internal notes (private, customers never see)
- [ ] Saved replies (reusable responses for common questions)
- [ ] Conversation labels (New Customer, VIP, Refund, Complaint, Urgent, Wholesale, Follow-up)
- [ ] Labels searchable and filterable

**Customer CRM**
- [ ] Customer profile (Name, Phone, Email, Facebook/Instagram ID, Address)
- [ ] Customer notes
- [ ] Customer tags (VIP, Frequent Buyer, Wholesale, etc.)
- [ ] Conversation history
- [ ] Order history
- [ ] Lifetime spend
- [ ] Last purchase date
- [ ] Last activity
- [ ] Assigned agent

**Dashboard**
- [ ] Conversations list + chat window
- [ ] Orders list + order details
- [ ] Products list + manual add/edit + sync status
- [ ] Customers list + profiles
- [ ] Settings (AI config, business profile, shipping, refund, integrations, team, roles)
- [ ] Basic analytics (conversations, AI resolution rate, human takeover rate, orders, response time)
- [ ] Notification center (AI failed, human takeover required, sync failed, token expired)

**Role-Based Access Control (RBAC)**
- [ ] Roles: Workspace Owner, Admin, Manager, Sales Agent, Customer Support Agent
- [ ] Permissions: Manage products, Reply to messages, Edit orders, Delete conversations, Configure AI, Manage billing, Invite team members, View analytics

**Audit & Security**
- [ ] Workspace-wide audit logs (login, settings changes, AI config updates, sync, order edits, role changes, conversation assignments)
- [ ] Rate limiting (per workspace, per user, per IP, per API key)
- [ ] Secrets management (API keys, tokens, credentials stored securely)
- [ ] Order audit trail (every order event logged)

**Infrastructure**
- [ ] Authentication (JWT + refresh tokens + OAuth for Shopify/Facebook)
- [ ] Multi-tenant workspace (one business per workspace)
- [ ] Business settings (hours, shipping, refund policy, AI personality)
- [ ] WebSocket real-time updates (messages, AI replies, human replies, typing indicators, agent presence, assignment changes, order status)
- [ ] Background job queues (AI, Product Sync, Order, Notification, Webhook, Calendar, Cleanup, Analytics)

### Out of Scope (V1)

- Visual search (image recognition)
- Ad intent recognition
- Multi-language AI (one language per workspace)
- Advanced marketing automation (segmentation, campaigns, coupons)
- Mobile apps (responsive web only)
- Predictive analytics
- Voice calling
- Multi-store management
- Marketplace integration (Amazon, Daraz, etc.)
- Warehouse management
- Digital products
- Partial orders / split shipments

## Technical Architecture

| Component | Technology |
|-----------|------------|
| Backend | Node.js + TypeScript + NestJS |
| Frontend | Next.js + React + TypeScript |
| Database | Managed PostgreSQL (Supabase/Neon) + Prisma ORM |
| Vector Search | PostgreSQL + pgvector |
| Cache | Redis (Upstash/Redis Cloud) |
| Queue | BullMQ (separate queues: AI, Product Sync, Order, Notification, Webhook, Calendar, Cleanup, Analytics) |
| API | REST |
| Real-time | WebSockets (Socket.IO) |
| AI | OpenAI API (with abstraction layer for future model swapping) |
| Auth | JWT + Refresh Tokens + OAuth (Shopify/Facebook) |
| Storage | Cloudflare R2 or Amazon S3 |
| Deployment | Vercel (frontend) + Railway/Render (backend) |
| Monitoring | Sentry |
| CI/CD | GitHub Actions |
| Rate Limiting | Per workspace, user, IP, API key |
| Secrets | Secure vault (not plain text in database) |

## Data Models

### Product
- Product ID, Workspace ID, Platform Product ID, SKU, Name, Description, Category, Brand
- Price, Compare Price, Cost Price, Currency
- Stock Quantity, Stock Status
- Images[], Thumbnail
- Status, Visibility, Tags[]
- Variants[] (color, size, price, stock)
- Custom Fields (JSON)
- Created At, Updated At, Last Synced

### Conversation
- Conversation ID, Workspace ID, Customer ID
- Platform (Facebook/Instagram)
- Assigned Agent, Assigned Team
- AI Enabled, Status (Unassigned/Assigned to Agent/Assigned to Team/Waiting for Customer/Waiting for Internal Review/Closed)
- Priority, Labels[]
- Last Activity, Unread Count
- Order Linked

### Message
- Message ID, Conversation ID
- Sender (User/AI/Human)
- Text, Attachments[]
- AI Confidence, Intent
- Status (Read/Delivered/Error)
- Timestamp

### Customer
- Customer ID, Workspace ID
- Name, Phone, Email
- Facebook ID, Instagram ID
- Address, Notes, Tags[]
- Lifetime Spend, Last Purchase, Last Activity
- Assigned Agent
- Created At, Updated At

### Order
- Order ID, Workspace ID, Customer ID, Conversation ID
- Platform, Status
- Items[], Shipping Address, Billing Address
- Phone, Email
- Total, Subtotal, Discount, Shipping, Tax
- Payment Status
- Audit Trail[] (every order event logged)
- Created At, Updated At

### Knowledge Base
- Document ID, Workspace ID
- Title, Content, Category (FAQ/Shipping/Refund/Warranty/Hours/Payment/Location/Contact)
- Embedding (vector for semantic search)
- Created At, Updated At

### Saved Reply
- Reply ID, Workspace ID
- Title, Content, Shortcut
- Created By, Created At

### Audit Log
- Log ID, Workspace ID, User ID
- Action, Resource Type, Resource ID
- Details (JSON), Timestamp

### Notification
- Notification ID, Workspace ID, User ID
- Type, Title, Message
- Read, Created At

## Build Order (Revised)

**Phase 1: Foundation**
- Authentication → Workspace → Database → RBAC → Business Settings

**Phase 2: Core UI**
- Dashboard Shell → Conversations View → Orders View → Products View → Customers View → Settings

**Phase 3: Messaging**
- Messaging Integration → Webhook Receiver → Conversation Storage → Customer Database → WebSocket Real-time

**Phase 4: Store Integration**
- Product Sync → Inventory Sync → Customer Sync → Order Sync

**Phase 5: Knowledge Base**
- Knowledge Base CRUD → Document Embedding → Vector Search → Prompt Management

**Phase 6: AI Engine**
- AI Abstraction Layer → Intent Detection → Response Generation → Confidence Scoring → Human Handoff

**Phase 7: Order Automation**
- Order Creation → Order Lookup → Order Status Updates

**Phase 8: Helpdesk Features**
- Conversation Assignment → Internal Notes → Saved Replies → Labels → Notifications → Audit Logs

**Phase 9: Polish**
- Rate Limiting → Secrets Management → Error Handling → Performance Optimization → Load Testing

## Failure Modes & Rollback

- **AI Failure:** Confidence < 70% → assign to human, notify customer
- **Human Fallback:** "Take Over" button stops AI, "Resume AI" continues automation
- **Emergency Stop:** Workspace-level AI on/off switch
- **API Rate Limits:** Queue with exponential backoff, notify admin
- **Platform Downtime:** Queue messages, retry when service resumes
- **Store API Failure:** Continue general questions, disable stock checks, skip order creation
- **Product Sync Failure:** Keep last successful catalog, retry automatically
- **Database Failure:** Transactions for critical operations, friendly errors, retry background jobs

## Testing Priority

1. **Critical:** Message delivery, order creation, webhook processing, auth, AI-to-human handoff, RBAC
2. **High:** Product sync, inventory updates, customer data integrity, queue processing, knowledge base search
3. **Medium:** AI response quality, dashboard functionality, analytics accuracy, notifications

**Targets:** Unit tests >=80%, Integration tests for all critical workflows, E2E tests for core journeys, Load testing before production

## Success Criteria

### Functional
- Business can connect Facebook/Instagram and receive AI responses within 1 hour
- AI answers 95%+ of product questions correctly
- Orders are created reliably via chat
- Human handoff works seamlessly
- Dashboard shows real-time conversation updates
- RBAC controls access correctly
- Knowledge base improves answer quality

### Performance
- Average AI response time under 3 seconds
- Dashboard page load under 2 seconds
- WebSocket latency under 500 ms

### Reliability
- 99.9% message delivery success
- Zero duplicate orders
- Zero lost conversations
- Automatic recovery from temporary API failures

### Scalability
Support at least:
- 1,000 businesses
- 100,000 products
- 1 million messages
- 500 concurrent agents

without requiring architectural changes
