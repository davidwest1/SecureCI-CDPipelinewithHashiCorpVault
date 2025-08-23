# Secure CI/CD Pipeline with HashiCorp Vault
<h2>Description</h2>
This project consists of a implementing HashiCorp Vault to securely manage secrets in CI/CD pipelines, addressing the common security flaw of hardcoded credentials in source code.
<br />

<h2>Environments and Utilities</h2>

- <b>Ubuntu Linux VM</b>
- <b>Bash Scripting</b>
- <b>HashiCop Vault</b>

<h2>Project Setup</h2>
The first thing I did was launch a  Linux based VM with HashiCorp Vault installed and configured the vault server address and verified it's operational state.
<br />
<img width="1892" height="426" alt="Screen Shot 2025-08-22 at 15 10 57 PM" src="https://github.com/user-attachments/assets/3b35c8dd-7042-4550-9345-227641b9dd91" />
<br />
<br />
Next I observed the vault's sealed state and unsealed it using three unseal keys generated during the initialization of the vault. 
<img width="1891" height="883" alt="Screen Shot 2025-08-22 at 15 12 01 PM" src="https://github.com/user-attachments/assets/66195aec-953c-4571-995b-37db87c3a323" />
<br />
<br />
Then I logged into the vault using a root access token provided during setup. I enabled a key/value secrets engine at a custom path and structured the vault storage to hold application credentials securely.
<img width="1884" height="438" alt="Screen Shot 2025-08-22 at 15 12 43 PM" src="https://github.com/user-attachments/assets/3a9d2fcf-eb19-4556-8b83-b5ad12b1cf45" />
<br />
<br />
I defined a CryptOps policy to manage the secrets under TFMSecrets/* and granted permissions for reading, updating, deleteing, and listing secrets. 
<img width="1903" height="117" alt="Screen Shot 2025-08-22 at 15 14 02 PM" src="https://github.com/user-attachments/assets/ca6fbf85-8e62-48bf-aa80-9ebf00c55c9e" />
<br />
<br />
Next the vault token was generated and tied to this policy.
<img width="1871" height="188" alt="Screen Shot 2025-08-22 at 15 14 24 PM" src="https://github.com/user-attachments/assets/e608a222-d83a-45e0-92ae-659673e55c6f" />
<br />
<br />
Finally, I created application secrets within the vault (API key and database credentials) and verified secret storage and retrieval with vault commands.
<img width="1885" height="197" alt="Screen Shot 2025-08-22 at 15 14 42 PM" src="https://github.com/user-attachments/assets/9a3193a2-6d21-48b5-8939-96fe7a7489e1" />
<br />
<br />
<h2>Key Learnings</h2>

- <b>Secrets Management: Centralized secret storage mitigates credential exposure risks.</b>
- <b>RBAC Policies: Fine-grained access controls prevent unauthorized access.</b>
- <b>CI/CD Security: Dynamic secret injection strengthens pipeline security.</b>
- <b>Vault Operations: Gained hands-on experience with initialization, sealing/unsealing, policies, and lifecycle management.</b>
