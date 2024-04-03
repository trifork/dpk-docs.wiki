The quantity of graphs and data on the Grafana dashboard could be reduced. Nonetheless, at present, it provides a lot of useful information for conducting system tests.

* `Error logs`: All errors occurred for any service in the system
* `REST service`: REST service logs, number of successfully created messages in the data base and when they were created, successful and failed requests. Any request/messages that fails or are rejected must be handle by the requester.
* `Dispatcher service`: Number of request dispatched to Digital Post and Strålfors dispatcher + number of failed dispatches. `Messages dispatched` shows number of messages dispatched to Digital Post and Strålfors. `Dispatched SUCCESSFULLY` shows the number of these messages that has status successful. Here the delay of the receipt service for Digital Post messages must be taking into account.
* `Digital Post dispatcher`: Logs for Digital Post dispatcher service including the message status of the Digital Post messages from the receipt service.  Number of batches sent to digital post and the status of the messages in these batches.
* `Strålfors dispatcher`: Logs for Strålfors dispatcher service including the message status of the Strålfors messages returned directly from Strålfors.
* `PDF service`: Log for PDF service and any errors that have occurred 
* `Receipt service`: Log for receipt service and when the receipts were last fetched.
* `Enrollment service`: Log for enrollment service and when an enrollment list were last fetched.
* `Memory`: Memory usage of all services compared to the memory limit
* `Others`: Number of pods and number of dead pods + CPU usage

JSON model for the Grafana dashboard can be found in the flux repository `(\dpk-flux\grafana)`. 