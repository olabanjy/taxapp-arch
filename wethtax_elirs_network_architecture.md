# Wethtax–eLIRS Network & VPN Architecture (Mermaid Diagram)

## Architecture Diagram (Mermaid)

```mermaid
flowchart LR
    %% WETHTAX SIDE
    subgraph WT["Wethtax - DigitalOcean"]
        direction TB

        subgraph WT_Stg["Staging / UAT Environment"]
            WT_ST_APP["Staging App & API Servers (Django)"]
            WT_ST_LB["Staging Load Balancer / VPN Gateway\nStatic IP: WT_ST_PUBLIC_IP"]
        end

        subgraph WT_Prod["Production Environment"]
            WT_PR_APP["Production App & API Servers (Django)"]
            WT_PR_LB["Production Load Balancer / VPN Gateway\nStatic IP: WT_PR_PUBLIC_IP"]
        end
    end

    %% ELIRS SIDE
    subgraph EL["eLIRS Data Centre / Network"]
        direction TB

        subgraph EL_UAT["UAT Environment"]
            EL_U_VPN["UAT VPN Gateway (IPSec / SSL)"]
            EL_U_API["UAT API Cluster (eLIRS APIs)"]
        end

        subgraph EL_PR["Production Environment"]
            EL_P_VPN["Production VPN Gateway (IPSec / SSL)"]
            EL_P_API["Production API Cluster (eLIRS APIs)"]
        end
    end

    %% TRAFFIC INSIDE WETHTAX
    WT_ST_APP -->|"HTTPS 443"| WT_ST_LB
    WT_PR_APP -->|"HTTPS 443"| WT_PR_LB

    %% VPN TUNNELS
    WT_ST_LB <-->|"Site-to-Site VPN Tunnel (Staging ↔ UAT)"| EL_U_VPN
    WT_PR_LB <-->|"Site-to-Site VPN Tunnel (Prod ↔ Prod)"| EL_P_VPN

    %% TRAFFIC INSIDE ELIRS
    EL_U_VPN -->|"Internal Network"| EL_U_API
    EL_P_VPN -->|"Internal Network"| EL_P_API
```

---

## 4.5 Diagram Explanation (For Non‑Technical Stakeholders)

This section explains the network architecture in simple business language so eLIRS management, compliance teams, or IT leadership can quickly understand how Wethtax will securely connect to the eLIRS backend.

### **1. Two Completely Separate Environments**
Wethtax and eLIRS will connect over **two isolated VPN tunnels**:
- **Wethtax Staging → eLIRS UAT**  
  Used for testing, certification, and integration validation.
- **Wethtax Production → eLIRS Production**  
  Used for real taxpayer filing and payment traffic.

These environments never mix, which ensures:
- No test data enters production  
- No production data enters staging  
- Safe rollout and troubleshooting  

---

### **2. Double Encryption for All Data**
Every request Wethtax sends to eLIRS is encrypted twice:

1. **HTTPS (TLS encryption)** between Wethtax servers and the VPN gateway  
2. **IPSec or SSL VPN encryption** between Wethtax and eLIRS networks

This guarantees:
- No exposure on the public internet  
- No tampering or interception  
- Strict confidentiality for taxpayer data (BVN, NIN, RC numbers, etc.)

---

### **3. Strict IP Whitelisting**
Only IP addresses explicitly provided by Wethtax will be allowed to access eLIRS systems.

- Wethtax Staging IP → allowed only on eLIRS UAT  
- Wethtax Production IP → allowed only on eLIRS Production  

All other connections are automatically blocked.

---

### **4. Mutual Authentication (mTLS)**
Both sides authenticate each other using digital certificates (X.509).  
This ensures:
- Only Wethtax systems can call eLIRS  
- Only eLIRS systems can respond  
- No impersonation or spoofing is possible  

This is the highest level of API security available.

---

### **5. Internal Routing Inside eLIRS**
Once traffic enters the eLIRS VPN gateway:
- It is forwarded **only to internal API servers**
- No public exposure occurs
- All traffic remains inside the controlled eLIRS data centre network

---

### **6. No Public Access for eLIRS APIs**
Wethtax connects to eLIRS **exclusively over VPN**, meaning:
- eLIRS APIs are *not* exposed to the open internet  
- Only Wethtax (and any other whitelisted partners) can reach them  
- The system remains shielded from cyber attacks  

---

### **7. Optional Webhook Behaviour**
If eLIRS supports webhooks (status callbacks), they may:
- Send them through the same VPN, or  
- Send them to a Wethtax public endpoint that is access‑controlled by IP and mTLS  

Either option maintains confidentiality and integrity.

---

### **Summary**
The architecture guarantees that:
- All Wethtax → eLIRS traffic is secure  
- All environments are isolated  
- Only authorized systems communicate  
- Sensitive taxpayer information remains protected  

This design meets enterprise‑grade security standards and aligns with Nigerian regulatory expectations for taxpayer data protection.

---

## File Information
This Markdown file contains the official VPN architecture diagram for inclusion in the Wethtax–eLIRS Integration Document.
