
                                        Multi-Site NGINX Load Balancer (Static Website Hosting)

This project demonstrates how to host and manage multiple static websites on a single server using NGINX as a reverse proxy and load balancer.
Each website runs independently on its own local port, served by a lightweight Python HTTP server, while NGINX distributes and manages incoming traffic, 
ensuring efficient routing and scalability.NGINX listens on port 80 and routes client requests to these backend servers (8001 and 8002) efficiently.
The project also includes a version-controlled workflow (using Git & GitHub) and uses Tooplate HTML templates as the front-end designs for each site.

                                                     🎯 Aim

The aim of this project is to:
   1. Learn how to deploy multiple static websites on a single Linux server.
   2. Implement NGINX as a load balancer and reverse proxy for serving multiple backend servers.
   3. Understand the process of setting up, documenting, and version controlling a web hosting environment using Git.
   4. Gain hands-on experience with basic DevOps workflow — from setup, service management, to web serving.
   5. Demonstrate how static websites can be hosted locally or in production without using heavy frameworks.

                                                         Workflow Summary

1. Download templates from tooplate.com
2. Unzip and move them to /var/www/site1 and /var/www/site2.
3. Run each site locally using:

      python3 -m http.server 8001 --directory /var/www/site1
      python3 -m http.server 8002 --directory /var/www/site2

4. Configure NGINX as a reverse proxy to load-balance between these two servers.
5. Create systemd services for automation (start on boot, easy control).
6. Test the setup by visiting my server’s IP in the browser.
7. Initialise Git, commit the files, and push to GitHub for documentation.      
