# JDE Orchestration → MuleSoft Integration

A MuleSoft System API that exposes JD Edwards EnterpriseOne Address Book functionality (P01012) as a modern REST API, enabling seamless integration without proprietary connectors.

[![MuleSoft](https://img.shields.io/badge/MuleSoft-4.9.8-blue)](https://www.mulesoft.com/)
[![JDE](https://img.shields.io/badge/JDE-EnterpriseOne-orange)](https://www.oracle.com/applications/jd-edwards/)
[![Java](https://img.shields.io/badge/Java-17-green)](https://openjdk.org/)

---

## 📋 Table of Contents

- [Overview](#overview)
- [Architecture](#architecture)
- [How It Works](#how-it-works)
- [JDE Orchestration Details](#jde-orchestration-details)
- [API Endpoints](#api-endpoints)
- [Configuration](#configuration)
- [Building & Running](#building--running)
- [Testing](#testing)
- [Deployment](#deployment)
- [Business Value](#business-value)

---

## 🎯 Overview

### Executive Summary

**This project demonstrates how to modernize JD Edwards integrations by creating a JDE orchestration that wraps the P01012 address lookup flow and exposing it as a REST API through MuleSoft, enabling any application to retrieve JDE address data through a modern, governed interface.**

### What Problem Does This Solve?

Traditional JDE integrations require:
- ❌ Proprietary connectors
- ❌ Direct database access
- ❌ Custom BSSV/JDE Web Services development
- ❌ Tight coupling to JDE internals

This solution provides:
- ✅ **Standard REST API** - No special connectors needed
- ✅ **Business Logic Preservation** - All JDE validations enforced
- ✅ **Decoupled Architecture** - Safe for JDE upgrades
- ✅ **Modern Integration** - Works with Salesforce, mobile apps, portals
- ✅ **Centralized Governance** - Security & policies in MuleSoft

---

## 🏗️ Architecture

### High-Level Architecture

```
┌─────────────────┐
│  External Apps  │  (Salesforce, Mobile, Portal, etc.)
│   Consumers     │
└────────┬────────┘
         │ REST/JSON
         ↓
┌─────────────────────────────────────────┐
│       MuleSoft System API               │
│  ┌────────────────────────────────────┐ │
│  │  HTTP Listener (Port 8081)         │ │
│  └──────────────┬─────────────────────┘ │
│                 ↓                        │
│  ┌────────────────────────────────────┐ │
│  │  DataWeave Transformation          │ │
│  └──────────────┬─────────────────────┘ │
│                 ↓                        │
│  ┌────────────────────────────────────┐ │
│  │  JDE Connector v2.0                │ │
│  │  (REST Connect - No Proprietary)   │ │
│  └──────────────┬─────────────────────┘ │
└─────────────────┼───────────────────────┘
                  │ HTTPS/REST
                  ↓
┌─────────────────────────────────────────┐
│     JDE AIS (Orchestration Server)      │
│  ┌────────────────────────────────────┐ │
│  │  P01012_Address_Orchestration      │ │
│  └──────────────┬─────────────────────┘ │
│                 ↓                        │
│  ┌────────────────────────────────────┐ │
│  │  test_form_req                     │ │
│  │  (Form Request)                    │ │
│  └──────────────┬─────────────────────┘ │
└─────────────────┼───────────────────────┘
                  │ Internal
                  ↓
┌─────────────────────────────────────────┐
│    JD Edwards EnterpriseOne Core        │
│  ┌────────────────────────────────────┐ │
│  │  P01012 - Work With Addresses      │ │
│  └──────────────┬─────────────────────┘ │
│                 ↓                        │
│  ┌────────────────────────────────────┐ │
│  │  Business Functions                │ │
│  └──────────────┬─────────────────────┘ │
│                 ↓                        │
│  ┌────────────────────────────────────┐ │
│  │  Address Book Tables               │ │
│  └────────────────────────────────────┘ │
└─────────────────────────────────────────┘
```

### Component Responsibilities

| Layer | Component | Responsibility |
|-------|-----------|----------------|
| **Integration** | MuleSoft System API | Authentication, transformation, routing, error handling |
| **Orchestration** | JDE AIS Server | REST endpoint exposure, session management |
| **Business Logic** | JDE Orchestration | Workflow automation, form interaction |
| **Application** | P01012 Form | Business validations, data access |
| **Data** | JDE Tables | Persistent storage |

---

## ⚙️ How It Works

### End-to-End Flow

```
1️⃣ External App
   └─> POST /orchestrator/P01012_Adresss_Orchestration
       Content-Type: application/json
       Body: { "alphaName": "SMITH" }

2️⃣ MuleSoft System API
   ├─> Receives request on port 8081
   ├─> Validates & transforms input (DataWeave)
   ├─> Adds authentication headers
   └─> Calls JDE AIS Server

3️⃣ JDE AIS (Orchestration Server)
   ├─> Receives REST request
   ├─> Authenticates with JDE
   ├─> Executes P01012_Address_Orchestration
   └─> Returns JSON response

4️⃣ JDE Orchestration (P01012_Address_Orchestration)
   ├─> Initiates Form Request: test_form_req
   └─> Executes automated workflow

5️⃣ Form Request (test_form_req)
   ├─> Opens P01012 form
   ├─> SetControlValue (Alpha Name = "SMITH")
   ├─> DoAction (Find)
   ├─> SelectRow (First match)
   ├─> ReturnFormData (Grid + Form fields)
   └─> Returns structured data

6️⃣ P01012 Form
   ├─> Applies all business validations
   ├─> Calls business functions
   ├─> Queries Address Book tables
   └─> Returns address records

7️⃣ Response Flow (Reverse)
   └─> JDE → AIS → MuleSoft → External App
       {
         "ServiceRequest1": {
           "forms": [{
             "fs_P01012_W01012B": {
               "data": {
                 "gridData": {
                   "rowset": [...]
                 }
               }
             }
           }]
         }
       }

8️⃣ MuleSoft Transformation
   └─> Extract & simplify response
       [
         {
           "addressNumber": "1001",
           "alphaName": "SMITH COMPANY",
           "city": "DENVER",
           ...
         }
       ]
```

---

## 🎯 JDE Orchestration Details

### Orchestration Configuration

**Name:** `P01012_Address_Orchestration`  
**Purpose:** Expose Address Book search as REST API  
**Type:** Workflow Orchestration

### Flow Structure

```
┌─────────────────────────────────────┐
│   P01012_Address_Orchestration      │
├─────────────────────────────────────┤
│                                     │
│   Start                             │
│     │                               │
│     ↓                               │
│   ┌─────────────────────────────┐   │
│   │  Form Request               │   │
│   │  test_form_req              │   │
│   └─────────────────────────────┘   │
│     │                               │
│     ↓                               │
│   End                               │
│                                     │
└─────────────────────────────────────┘
```

### Form Request: test_form_req

**Application:** P01012 - Work With Addresses  
**Form:** W01012B  

**Action Sequence:**

1. **SetControlValue**
   - Field: Alpha Name
   - Value: From input parameter
   - Purpose: Set search criteria

2. **DoAction (Find)**
   - Action: Execute search
   - Effect: Queries Address Book tables
   - Result: Populates grid with matching records

3. **SelectRow**
   - Row: First matching record
   - Purpose: Focus on search result

4. **ReturnFormData**
   - Returns: Grid data + Form fields
   - Format: JSON structure
   - Content: Address details

### What This Approach Provides

| Capability | Benefit |
|------------|---------|
| **UI Automation** | Mimics human interaction with P01012 |
| **Business Logic** | All JDE validations automatically enforced |
| **No Coding** | Visual configuration in JDE Orchestrator Studio |
| **Maintainable** | Changes in orchestration, not in code |
| **Traceable** | Full audit trail in JDE |

---

## 🔌 API Endpoints

### POST /orchestrator/P01012_Adresss_Orchestration

Search Address Book records by Alpha Name.

**Request:**
```http
POST http://localhost:8081/orchestrator/P01012_Adresss_Orchestration
Content-Type: application/json

{
  "alphaName": "SMITH"
}
```

**Response (Success):**
```json
[
  {
    "addressNumber": "1001",
    "alphaName": "SMITH COMPANY",
    "addressLine1": "123 MAIN ST",
    "city": "DENVER",
    "state": "CO",
    "postalCode": "80202",
    "country": "US"
  }
]
```

**Response (Error):**
```json
{
  "error": true,
  "message": "An error occurred while calling JDE Orchestrator",
  "timestamp": "2025-11-28T05:45:00Z"
}
```

---

## ⚙️ Configuration

### Prerequisites

- **MuleSoft Runtime:** 4.9.8+
- **Java:** 17
- **JDE AIS Server:** Configured and accessible
- **JDE Orchestration:** P01012_Address_Orchestration deployed

### Environment Variables

Configure in `src/main/resources/config.properties`:

```properties
# JDE Configuration
jde.username=your_jde_username
jde.password=your_jde_password
jde.host=your-jde-server.com
jde.port=7077
jde.protocol=HTTP  # or HTTPS
jde.basePath=/jderest/v3/orchestrator

# HTTP Listener Configuration
http.host=0.0.0.0
http.port=8081
```

### Maven Configuration

The project uses:
- **Mule Maven Plugin:** 4.3.0
- **Mule Runtime:** 4.9.8
- **Java Target:** 17

### Connector Installation

The JDE connector (v2.0.0) must be installed to your local Maven repository:

```bash
mvn install:install-file \
  -Dfile=src/main/resources/mule-plugin-jde-orchestrator-savy-api-2.0.0-mule-plugin.jar \
  -DgroupId=e5c02810-ef86-427e-8e6b-f3d3abe55974 \
  -DartifactId=jde-orchestrator-savy-api \
  -Dversion=2.0.0 \
  -Dpackaging=jar \
  -Dclassifier=mule-plugin
```

---

## 🚀 Building & Running

### Build the Application

```bash
mvn clean package -DskipTests
```

Output: `target/jde-orchestrator-integration-1.0.0-mule-application.jar`

### Run Locally (Anypoint Studio)

1. Import project into Anypoint Studio
2. Update `config.properties` with your JDE credentials
3. Right-click project → Run As → Mule Application

### Run with Standalone Runtime

```bash
# Using the working configuration
cd /Users/sarvarth.bhatnagar/jde-orch-simple-integration/jde-orchestrator

# Build
mvn clean package -DskipTests

# Run
java -jar target/jde-orchestrator-integration-1.0.0-standalone.jar
```

### Run with Docker

```bash
# Build Docker image
docker build -t jde-mule-app .

# Run container
docker run -d --name jde-mule-app -p 8081:8081 jde-mule-app

# Check logs
docker logs -f jde-mule-app
```

---

## 🧪 Testing

### Manual Testing

```bash
# Test the endpoint
curl -X POST http://localhost:8081/orchestrator/P01012_Adresss_Orchestration \
  -H "Content-Type: application/json" \
  -d '{
    "alphaName": "SMITH"
  }'
```

### Test with Sample Payloads

```bash
# Search by Alpha Name
curl -X POST http://localhost:8081/orchestrator/P01012_Adresss_Orchestration \
  -H "Content-Type: application/json" \
  -d '{
    "alphaName": "ABC"
  }'

# Empty search (returns all)
curl -X POST http://localhost:8081/orchestrator/P01012_Adresss_Orchestration \
  -H "Content-Type: application/json" \
  -d '{}'
```

### Integration Testing

```bash
# Run MUnit tests
mvn test

# Run with coverage
mvn clean test jacoco:report
```

---

## 📦 Deployment

### Deploy to CloudHub

```bash
mvn clean deploy -DmuleDeploy
```

### Deploy to Runtime Fabric

```bash
mvn clean deploy -DmuleDeploy \
  -Dmule.env=production \
  -Danypoint.platform.client_id=your_client_id \
  -Danypoint.platform.client_secret=your_client_secret
```

### Deploy to On-Premise Runtime

1. Build the application: `mvn clean package`
2. Copy JAR to `$MULE_HOME/apps/`
3. Runtime will auto-deploy

---

## 💼 Business Value

### Capabilities Enabled

| Capability | Description |
|------------|-------------|
| **Address Lookup** | Search Address Book by Alpha Name |
| **Real-time Data** | Live queries against JDE |
| **Business Rules** | All JDE validations enforced |
| **Extensible** | Easy to add more orchestrations |

### Integration Opportunities

- **Salesforce:** Real-time address validation during lead/account creation
- **E-Commerce:** Customer address verification at checkout
- **Mobile Apps:** Address lookup for field service
- **Portals:** Self-service address management
- **BI Tools:** Address data for analytics

### Business Benefits

✅ **Faster Time-to-Market** - No custom JDE development required  
✅ **Lower TCO** - Standard REST integration vs. proprietary connectors  
✅ **Reduced Risk** - Decoupled from JDE core, upgrade-safe  
✅ **Better Governance** - Centralized API management in MuleSoft  
✅ **Reusability** - One API, many consumers  

---

## 📁 Project Structure

```
jde-orchestration-integration/
├── pom.xml                          # Maven configuration
├── mule-artifact.json               # Mule application descriptor
├── src/
│   ├── main/
│   │   ├── mule/
│   │   │   └── jde-orchestrator-flow.xml   # Main integration flow
│   │   └── resources/
│   │       ├── config.properties           # Configuration
│   │       ├── log4j2.xml                  # Logging configuration
│   │       ├── swagger.json                # API specification
│   │       └── exchange.json               # Exchange metadata
│   └── test/
│       └── resources/
│           └── sample-payloads/            # Test data
├── Dockerfile                       # Docker container config
├── README.md                        # This file
└── SETUP-SUMMARY.md                # Detailed setup guide
```

---

## 🔧 Troubleshooting

### Common Issues

**Issue:** Connection refused to JDE server  
**Solution:** Verify JDE AIS server is running and accessible. Check `jde.host` and `jde.port` in config.properties.

**Issue:** Authentication failed  
**Solution:** Verify JDE credentials in config.properties. Ensure the user has permissions to execute orchestrations.

**Issue:** Orchestration not found  
**Solution:** Verify P01012_Address_Orchestration is deployed in JDE. Check orchestration name matches exactly.

**Issue:** Empty response  
**Solution:** Check JDE logs for errors. Verify Form Request is configured correctly in orchestration.

---

## 📚 References

- **JDE Orchestrator Documentation:** [Oracle Docs](http://docs.oracle.com/cd/E84502_01/learnjde/orchestrator.html)
- **MuleSoft Documentation:** [docs.mulesoft.com](https://docs.mulesoft.com/)
- **REST Connect:** [REST Connect Guide](https://docs.mulesoft.com/anypoint-exchange/to-deploy-using-rest-connect)

---

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

---

## 📄 License

This project is licensed under the MIT License - see the LICENSE file for details.

---

## 👥 Authors

- **Sarvarth Bhatnagar** - Initial work - [savy-mulesoft](https://github.com/savy-mulesoft)

---

## 🙏 Acknowledgments

- MuleSoft Community for REST Connect guidance
- Oracle JDE Team for Orchestrator documentation
- Enterprise integration patterns community

---

## 📞 Support

For support and questions:
- Create an issue in this repository
- Contact: [Your contact information]

---

**Built with ❤️ using MuleSoft and JD Edwards EnterpriseOne**
