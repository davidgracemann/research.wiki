### SensBee 
is essentially a "sensor data post office" — a central hub where IoT devices send their readings, and applications/people come to pick up that    
data.                                                                                                                                                     
                                                                                                                                                            
  Here's what each piece is doing in plain terms:                                                                                                           
   
  ---                                                                                                                                                       
 ###  The Core Problem They're Solving                          
                                  
  ▎ "I have 100 temperature sensors, air quality monitors, traffic counters etc. scattered around a city. How do I collect all their data in one place, 
  control who can read/write it, and react when something interesting happens?"                                                                             
  
  ---                                                                                                                                                       
  ### Point by Point — What Each Part Does                      
                                                                                                                                                            
  1. The Database (PostgreSQL + migrations)
                                                                                                                                                            
  - Stores everything permanently                           
  - Each sensor gets its own table — like giving each sensor its own filing cabinet drawer                                                                  
  - Columns in that drawer are defined when you register the sensor (e.g. "temperature", "humidity", "pressure")                                            
  - The drawer can have a ring buffer — "only keep the last 1000 readings, throw away old ones automatically"                                               
                                                                                                                                                            
  2. The Main Server (sb_srv)                                                                                                                               
                                                                                                                                                            
  - The front door of the whole system                      
  - Sensors knock on this door to drop off data
  - Applications knock on this door to ask for data back
  - Checks ID (authentication) before letting anyone in
                                                                                                                                                            
  3. Sensors Upload Data — Two Ways
                                                                                                                                                            
  - HTTP: sensor sends a POST request with JSON, done       
  - MQTT: sensor publishes to a topic like /api/sensors/<sensor-id>/<api-key> on the Mosquitto broker, the server is listening and picks it up automatically
  - Both paths hit the exact same logic once they're inside
                                                                                                                                                            
  4. API Keys + RBAC (The Bouncer)
                                                                                                                                                            
  - A sensor gets a WRITE key — a UUID it includes with every upload, proving it's allowed to write to that specific sensor slot                            
  - A dashboard app gets a READ key — it can pull data but never write
  - Roles (Admin, User, Guest, Root) control what users can do in the management UI                                                                         
  - Sensor permissions are separate — you can say "the Guest role can read sensor X but not sensor Y"

  5. The JavaScript Transform Service (Node.js)

  - Sometimes a sensor sends raw, weird data (e.g. a voltage reading that needs converting to degrees)                                                      
  - You write a small JavaScript snippet: return data.voltage * 0.0048828;
  - That script is stored in the database, and every time data arrives for that sensor, the server sends it to the Node.js service, runs the script in a    
  sandboxed V8 engine (so malicious scripts can't escape), gets the result back, and stores the transformed value instead
  - Scripts are compiled once and reused — it's fast
                                                                                                                                                            
  6. Event Handlers (Webhooks)
                                                                                                                                                            
  - You can say: "whenever sensor X gets new data, call this URL with that data"                                                                            
  - Optionally run the data through a transform script first before sending it to the webhook
  - This is how you chain SensBee into other systems (Slack alerts, external dashboards, custom processing)                                                 
                                                                                                                                                            
  7. The Event Engine (LES — Log & Event Service)                                                                                                           
                                                                                                                                                            
  - Every single thing that happens (data arrived, data deleted, request failed) gets recorded as a LogEvent
  - These flow through an internal queue and get saved to the database
  - At the same time they get broadcast via PostgreSQL's notification system so anything listening can react in real time                                   
  - The live WebSocket endpoint lets a browser dashboard see events as they happen
                                                                                                                                                            
  8. sb_event_handler (The Reactive Worker)                 

  - A separate process that sits and listens to those PostgreSQL notifications                                                                              
  - When it hears one, it runs the matching registered handler function
  - Designed to be extended: write a Rust function, tag it with #[task], it automatically registers itself and gets called — no wiring needed               
  - Has a watchdog: if a task crashes, it restarts with exponential backoff                                                                                 
                                                                                                                                                            
  9. SBMI (The Management UI)                                                                                                                               
                                                            
  - A plain JavaScript web page served by Nginx on port 8082                                                                                                
  - Lets a human log in, create sensors, manage users/roles, set up transformers and event handlers, view live data
  - Talks to the REST API directly from the browser                                                                                                         
  - No backend of its own — just API calls
                                                                                                                                                            
  10. sbc (The Power User's CLI)                            

  - A terminal tool for when you don't want to use the browser
  - Type commands like sensor create, user list, data load, ingest to push test data
  - Has ask <question> — describe what you want in plain English, Ollama LLM translates it to a SensBee command for you                                     
                                                                                                                                                            
  11. OpenTelemetry (The Observatory)                                                                                                                       
                                                                                                                                                            
  - Every request, every error, every metric gets shipped to a collector                                                                                    
  - From there it flows into a Grafana stack for dashboards and alerting
  - You can see: request latency, error rates, which sensors are most active, etc.                                                                          
                                                            
  ---                                                                                                                                                       
###   The Big Picture in One Sentence Per Layer                 
                                                                                                                                                            
  ┌────────────────┬───────────────────────────────────────────────────┐
  │     Layer      │                   What it does                    │                                                                                    
  ├────────────────┼───────────────────────────────────────────────────┤
  │ Sensor         │ Sends JSON over HTTP or MQTT                      │
  ├────────────────┼───────────────────────────────────────────────────┤
  │ Access control │ Checks your key or role before touching anything  │                                                                                    
  ├────────────────┼───────────────────────────────────────────────────┤                                                                                    
  │ Transform      │ Optionally reshapes the data via a user JS script │                                                                                    
  ├────────────────┼───────────────────────────────────────────────────┤                                                                                    
  │ Storage        │ Puts clean data into the sensor's own DB table    │
  ├────────────────┼───────────────────────────────────────────────────┤
  │ Events         │ Records everything that happened, broadcasts it   │
  ├────────────────┼───────────────────────────────────────────────────┤
  │ Reactions      │ Calls webhooks or runs tasks when events fire     │
  ├────────────────┼───────────────────────────────────────────────────┤
  │ Retrieval      │ REST API lets apps query data back out            │
  ├────────────────┼───────────────────────────────────────────────────┤                                                                                    
  │ Management     │ Web UI + CLI for humans to configure the system   │
  ├────────────────┼───────────────────────────────────────────────────┤                                                                                    
  │ Observability  │ Traces/metrics/logs exported to Grafana           │
  └────────────────┴───────────────────────────────────────────────────┘

  ---
###   The Core Design Philosophy
                            
  They want one platform that:
  1. Accepts data from dumb sensors that just know how to POST JSON or publish MQTT                                                                         
  2. Stores it cleanly without the sensor needing to know about schemas                                                                                     
  3. Lets you control access at a very fine grain (per-sensor, per-operation)                                                                               
  4. Lets you pipe data to other systems without changing the sensor code                                                                                   
  5. Scales to a Smart City deployment where you have hundreds of sensors and dozens of consuming applications 