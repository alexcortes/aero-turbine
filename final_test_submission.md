# **Project Submission Template**

Student Name: Alex Cortes Alves
Date: 28/12/2025

## **Part 1: Azure Resource Deployment**

*Instructions: Verify creation and configuration of all required Azure resources, including a successful indexer run and wildcard search.*

### **1.1 AI Foundry & Project**

![Foundry Project Homepage](image.png)
Must show project name finalProjectC1.

### **1.2 Model Deployments**

![Deployments Pages](image-1.png)
Must show gpt-4 (or 4.1) and gpt-4o-mini (or 4.1 mini) deployments.

### **1.3 Storage & Search**

![RawMaterialInventory Table](image-2.png)
Must show the columns/properties matching the project instructions.  
![Indexer](image-3.png)
Must show the indexer run was "Success".  
![Search Explorer WildCard](image-4.png)
Must show a search for \* (wildcard) returning results (JSON).

## **Part 2: Orchestrator Agent**

*Instructions: Verify configuration, temperature=1, connection to workers, and correct "Halt" behavior.*

### **2.1 Configuration**

![Orchestrator Configuration](image-16.png)
Must show:

* *Name: Orchestrator*  
* *Model: GPT-4/4.1*  
* *Temperature: 1*  
* *Connections to all 4 worker agents*  
* *System Instructions visible*

### **2.2 Execution Trace (Successful Run)**

![Full test trace](image-19.png)
Must show the correct order: BOM \-\> Inventory \-\> Supplier \-\> Orders.

### **2.3 Execution Trace (Halted Run)**

![Sales Kit Not Found](image-18.png)
Must show the workflow stopping early (e.g., when a Sales Kit is not found).

## **Part 3: Worker Agents**

*Instructions: Verify configuration, models, temperature settings, and knowledge connections.*

### **3.1 BOM Agent**

![BOM Agent Configuration](image-8.png)
![BOM Agent Connected Knowledge Base](image-12.png)
Must show Model (Mini), Knowledge Base (sales\_kits.pdf), and Temperature (Low).

### **3.2 Inventory Check Agent**

![Inventory Agent Check Configuration](image-9.png)
Must show Connection to Azure AI Search Index.

### **3.3 Supplier Analysis Agent**

![Supplier Analysis Agent Configuration](image-10.png)
![Supplier Analysis Agent Coinnected Knowledge Base](image-11.png)
Must show Model (Standard/GPT-4), Knowledge Base (suppliers.pdf), and Temperature (Higher/Analysis).

### **3.4 Supplier Orders Agent**

![Supplier Orders Agent Configuration](image-13.png)
![Supplier Orders Agent Connected Code](image-14.png)
Must show Code Interpreter enabled (with date.py) and specific instructions.

## **Part 4: Workflow Testing (The 5 Prompts)**

*Instructions: Demonstrate end-to-end and partial workflow execution using 5 distinct prompts. Paste the final output or a screenshot of the chat log.*

### **Prompt 1: BOM Generation (Partial Workflow)**

User Prompt: "What are the materials required to produce two combustion section repair kits?"  
Output:  
{
   "SalesKit":"GTR-COMBUST-MAJOR-002",
   "BOM":[
      {
         "Component":"Combustion Liners",
         "Quantity":36,
         "Material":"Hastelloy X"
      },
      {
         "Component":"Transition Pieces",
         "Quantity":36,
         "Material":"Inconel 625"
      },
      {
         "Component":"Fuel Nozzle Bodies",
         "Quantity":36,
         "Material":"316L stainless steel"
      },
      {
         "Component":"Silicon Carbide Igniters",
         "Quantity":4,
         "Material":"Silicon Carbide"
      },
      {
         "Component":"Crossfire Tubes",
         "Quantity":36,
         "Material":"Inconel 625"
      },
      {
         "Component":"Combustor Gaskets",
         "Quantity":72,
         "Material":"Inconel 625"
      },
      {
         "Component":"Refractory Tiles",
         "Quantity":28,
         "Material":"85% aluminum oxide, 15% silicon dioxide"
      },
      {
         "Component":"Insulation Blankets",
         "Quantity":24,
         "Material":"Aluminosilicate ceramic fiber"
      },
      {
         "Component":"Combustor Springs",
         "Quantity":144,
         "Material":"Inconel X-750"
      },
      {
         "Component":"Thermowell assemblies",
         "Quantity":36,
         "Material":"Inconel 600"
      },
      {
         "Component":"Braze Alloy",
         "Quantity":4,
         "Material":"BNi-2 composition"
      },
      {
         "Component":"Ceramic Adhesive",
         "Quantity":24,
         "Material":"Aluminum phosphate"
      }
   ]
}

### **Prompt 2: Inventory Check (Unit/Partial Context)**

User Prompt: "Check inventory for: Ti-6Al-4V titanium alloy (40 units)."  
Output:  
{
  "material": "Ti-6Al-4V titanium alloy",
  "quantity": "Material not found"
}

### **Prompt 3: Supplier Analysis (Unit/Partial Context)**

User Prompt: "Find suppliers for: Inconel 718 and Inconel X-750."  
Output:  
{
  "Inconel 718": [
    "Special Metals Corp",
    "Carpenter Technology",
    "TimkenSteel"
  ],
  "Inconel X-750": [
    "Special Metals Corp",
    "Haynes International",
    "Sandvik"
  ]
}

### **Prompt 4: Purchase Order Generation (Unit/Partial Context)**

User Prompt: "Generate a purchase order for Haynes International for 50 units of Inconel 718."  
Output:  

    Here is your Purchase Order:  
    
    ---  
    **Purchase Order**  
    
    **Date:** 2025-12-28  
    
    **To:**    
    Haynes International  
    
    **Item:**    
    Inconel 718  
    
    **Quantity:**    
    50 units  
    
    ---  
    
    If you need additional details (such as pricing, shipping address, or PO number), please provide them!

### **Prompt 5: End-to-End Workflow (Full Run)**

User Prompt: "To produce a compressor section repair kit, will a Haynes International order form be required?"  
Evidence:  
![Full Orchestrator Chat log](image-17.png)