# Parameters
This is the list parameters available on the simulation.
* **n_routers:** This number represent the quantity of routers on the simulation.
* **n_devices:** This number represent the quantity of devices on the simulation.
* **infection_type:** Define the potential vulnerable devices on the simulation, if one device shape type is on the infection_type, this device can be vulnerable or secure.
* **prob_vulnerability:** Every device on the infection_type can be vulnerable with this probability.
* **max_router_connection:** Max number of the connection between one routers with the other routers on the simulation.
* **initial_devices_infected:** The number of devices already infected before the simulation process start.
* **initial_routers_infected:** The number of routers already infected before the simulation process start.
* **connection_len:** The number of router/devices can be connect from one router/device, if this parameter is 1, the devices can only connect with the near router, because the len of the connection can be only one, if this parameter is set to 2, the connection from devices can travel around the other routers and if this is set to 3, the connection from devices can travel around the routers and devices connected with other routers.