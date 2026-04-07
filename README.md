# Project 1: Azure Governance Foundation
Built a hands-on Azure project focused on enforcing compliance, controlling resource sprawl, and improving cost visibility in a multi-team environment.
Implemented:

 ✔️ Structured resource organization using Resource Groups     
 ✔️ Azure Policy to block risky configurations (Public IP)     
 ✔️ Tagging strategy for cost tracking and ownership

💡 Key Takeaway:    
 Governance is the foundation for secure, scalable, and cost-efficient cloud environments.

🔽 Project Breakdown

🔹 Project Summary     
Implemented governance controls to standardize deployments, restrict insecure configurations, and improve cost transparency.

🔍 Problem    
Unstructured cloud usage leads to:    
 ◾ Cost overruns due to unused resources    
 ◾ Security risks from exposed services     
 ◾ Lack of ownership and accountability    

🛠 What I Built    
A governed Azure environment using:   
 ◾ Resource organization  
 ◾ Policy enforcement  
 ◾ Mandatory tagging  

🌍 Real-World Scenario   
In a mid-size organization,multiple teams (Dev, Testing,Infra) deploy resources independently.

Without governance:  
 ◾ Public IPs expose services to the internet  
 ◾ No tagging results in unclear billing  
 ◾ Idle resources increase unnecessary cost  

With governance in place:  
 ◾ Public exposure is blocked using policy  
 ◾ Resources are tagged for ownership and cost tracking  
 ◾ Deployments follow a standardized structure  

⚙️ Services & Why  
 ◾ Resource Groups → Logical organization of resources  
 ◾ Azure Policy → Enforce compliance and restrict risky configurations  
 ◾ Tags → Enable cost tracking and ownership visibility  

⭐ Key Highlights  
 ◾ Enforced mandatory tagging across resources  
 ◾ Blocked Public IP creation using policy  
 ◾ Standardized deployment structure  
 ◾ Improved cost visibility and accountability  

⚙️ Implementation  
 ◾ Created Resource Group → rg-governance-demo  
 ◾ Applied Tags → Environment, Owner, Project  
 ◾ Assigned Policy → Block Public IP creation  
 ◾ Validated → Non-compliant deployments denied  

📊 Outcome  
Achieved a secure, controlled, and compliant Azure environment with clear cost ownership and reduced risk exposure.

📚 What I Learned  
Governance is not an add-on. It is essential for building reliable, secure, and cost-efficient cloud systems.

1.Resource-group-creation
<img width="1908" height="877" alt="Resource-group-creation" src="https://github.com/user-attachments/assets/c4e10ff7-afb9-44a7-a183-db24600b8c3c" />

2.Resource-group-tag-assignment
<img width="1920" height="878" alt="Resource-group-tag-assignment" src="https://github.com/user-attachments/assets/f7ddcdde-57ad-45ce-ad2b-9673c7149c97" />

3.Policy created for not allow resource types
<img width="1912" height="832" alt="Policy created for not allow resource types" src="https://github.com/user-attachments/assets/1d9336e7-4913-429f-b639-277a0779a18d" />

4.Public-IP-Creation-block by policy
<img width="1916" height="985" alt="Public-IP-Creation-block by policy" src="https://github.com/user-attachments/assets/cf928c25-8300-4be5-8643-60a62e9626d9" />

5.Policy- Overall resource compliance
<img width="1907" height="877" alt="Policy- Overall resource compliance" src="https://github.com/user-attachments/assets/2ad39551-8adf-4d89-8c52-1c5a1e7a48a4" />
