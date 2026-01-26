### 1. Install MultiPlug
* From [MultiPlug-2.2-install.exe](https://github.com/British-Systems/MultiPlug/releases/latest/download/MultiPlug-2.2-install.exe)
* On a Windows PC
* Create Super User Account

### 2. Install MultiPlug.Ext.Network.Sockets
* Either using Multiplug.Ext.Nuget located at `/extensions/multiplug.ext.nuget/`
* OR from [www.nuget.org/api/v2/package/MultiPlug.Ext.Network.Sockets](https://www.nuget.org/api/v2/package/MultiPlug.Ext.Network.Sockets/)

### 3. Install MultiPlug.Ext.Hermes.Supervisory
* Either using Multiplug.Ext.Nuget located at `/extensions/multiplug.ext.nuget/`
* OR from [www.nuget.org/api/v2/package/MultiPlug.Ext.Hermes.Supervisory](https://www.nuget.org/api/v2/package/MultiPlug.Ext.Hermes.Supervisory/)

### 4. Enable the Supervisory Hermes Communication in MultiPlug.Ext.Hermes
* On the **Client** you wish to connect to navigate to `/extensions/MultiPlug.Ext.Hermes/supervisory/` within **MultiPlug.Ext.Hermes** and Enable Hermes Communications.
<img width="220" height="106" alt="image" src="https://github.com/user-attachments/assets/1812c189-622f-4f4a-a348-1da456b0d33b" />

* **Note** the IP Address and Port Number of **SupervisoryXMLRead** Event within **Multiplug.Ext.Network.Sockets**
* By default the Port Number is 50200

### 5. Navigate to Multiplug.Ext.Hermes.Supervisory
* `/extensions/multiplug.ext.hermes.supervisory/`
<img width="267" height="139" alt="image" src="https://github.com/user-attachments/assets/7bcc195f-c640-4762-b8ed-63042468f9de" />

### 6. Add a new Machine Connection
* Navigate to `/extensions/multiplug.ext.hermes.supervisory/connections/`
<img width="744" height="155" alt="image" src="https://github.com/user-attachments/assets/b999df14-2a62-47c7-8b01-1763a4fc932e" />

* Save the New Connection
<img width="97" height="88" alt="image" src="https://github.com/user-attachments/assets/9d0dacc4-acc4-4d0d-b927-eced34349fb4" />

### 7. Push the Recipe to MultiPlug.Ext.Network.Sockets
* This will connect Multiplug.Ext.Hermes.Supervisory to MultiPlug.Ext.Network.Sockets
<img width="267" height="160" alt="image" src="https://github.com/user-attachments/assets/3b75241c-55b8-4c72-ab3a-3c34c1407fb8" />

* Send Recipe
<img width="461" height="156" alt="image" src="https://github.com/user-attachments/assets/669a0eed-74da-4f18-9548-f62f699fe569" />

### 8. Set the IP Address and Port Number in MultiPlug.Ext.Network.Sockets
<img width="456" height="170" alt="image" src="https://github.com/user-attachments/assets/1425ff9e-ff2e-40a6-9d39-1f12b3b086b0" />

* A shortcut is available by clicking **View IP Address and Port Number**
<img width="407" height="120" alt="image" src="https://github.com/user-attachments/assets/090ffbce-3a66-461f-96f2-e6b0a0c5749c" />

* Use the details you **Noted** at step 4
<img width="600" height="332" alt="image" src="https://github.com/user-attachments/assets/ba7ee41b-5d31-4e98-b112-6e8ae0e89b0d" />

_**Known Bug (in 0.0.15)**_
* Navigate back to the Connection `/extensions/multiplug.ext.hermes.supervisory/connections/`
* Untick Enabled
* Save
* Tick Enabled
* Save

### 9. Restart MultiPlug
<img width="226" height="142" alt="image" src="https://github.com/user-attachments/assets/7e0cfeb5-b17f-4c84-87e1-23c9bc646871" />

### 10. Run a Board through the Hermes Machine
* Navigate to `/extensions/multiplug.ext.hermes.supervisory/`
* Machines will **auto populate** once the first Board has moved.
* Boards will be displayed

<img width="736" height="401" alt="image" src="https://github.com/user-attachments/assets/e23326eb-93d0-465b-9be7-3b7190a9f8e9" />






