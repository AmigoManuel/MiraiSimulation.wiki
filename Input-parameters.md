# Parámetros
Esta es la lista de parámetros disponibles en la simulación.
* **n_routers:** Este número representa la cantidad de routers en la simulación. 
* **n_devices:** Este número representa la cantidad de dispositivos IoT en la simulación. 
* **infection_type:** Define todos los dispositivos potencialmente vulnerables en la simulación, si un tipo de dispositivo (shape) está en la lista de infection_type, entonces este dispositivo puede ser vulnerable o seguro. 
* **prob_vulnerability:** Todo dispositivo en infection_type puede ser vulnerable dada esta probabilidad. 
* **max_router_connection:** Conexión máxima entre los routers de la red. 
* **initial_devices_infected:** Número de routers ya infectados antes de comenzar la simulación. 
* **initial_routers_infected:** Número de dispositivos ya infectados antes de comenzar la simulación. 
* **connection_len:** El número de saltos que puede dar una conexión (maliciosa o segura).