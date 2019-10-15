# Roadmap

## Version 1.0 - _Complete_
 * Proof of concept that Batch processor can use a set of computers to execute jobs
 * Fix all memory bugs, improve performance for large job volumes
## Version 2.0 - _Complete_
 * Change TCP communication to a REST Server
 * Upload payload once instead of per job (reduce bandwidth)
 * Split single installer into Server Installer and Worker Installer
 * Have all workers auto-update from server
 * Ensure network is robust to outages
 * Add status web page to server to check current load and connections
## Version 2.1 - _Complete_
 * Improve server status page to be more user friendly
 * Include a time history of performance
 * Include Chart.js for a better UI display
 * Clear stale payloads
 * Cancel all jobs on server and workers
## Version 2.2
 * Improve load balancing
 * Add worker information to status page
