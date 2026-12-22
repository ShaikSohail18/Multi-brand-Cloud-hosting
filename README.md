Multi-Brand Cloud Hosting Platform

A multi-site web hosting and infrastructure engineering project focused on Linux administration, web server configuration, HTTPS/TLS, traffic routing, and cloud infrastructure.

Overview

This project demonstrates how multiple independent websites can be hosted and served through a shared Linux-based web server environment.

Using two fictional business brands, Nexora Technologies and Vertex Digital, the project explores the infrastructure behind website delivery — from incoming HTTP requests and hostname-based routing to TLS configuration, server-side file permissions, and operational troubleshooting.

The objective is to progressively develop a practical, production-oriented understanding of web infrastructure and cloud operations.

Infrastructure Architecture

                 Website Visitors
                        |
                        v
                  Hostname Lookup
                        |
                        v
                 Local Host Mapping
                        |
                        v
                 Nginx Web Server
                        |
              +---------+---------+
              |                   |
              v                   v
        Nexora Website       Vertex Website
        nexora.local         vertex.local
              |                   |
              v                   v
        /var/www/nexora     /var/www/vertex

Both websites are served by the same Nginx instance using name-based virtual hosting.

Implemented Engineering Components

1. Linux Web Hosting

- Established separate document roots for independent website deployments.
- Configured Nginx server blocks to distinguish websites using hostname-based request routing.
- Configured website content and directory permissions for web server access.
- Validated website availability through browser requests and command-line testing.

2. HTTP and HTTPS Configuration

- Configured HTTP traffic on port 80 and HTTPS traffic on port 443.
- Generated a self-signed certificate and corresponding private key using OpenSSL.
- Configured Nginx TLS certificate and key references.
- Implemented HTTP-to-HTTPS redirection using HTTP 301 responses.
- Validated HTTPS responses and investigated certificate trust warnings.

3. Infrastructure Troubleshooting and Operations

- Examined Nginx access and error logs to investigate incoming requests and server behaviour.
- Generated and analysed HTTP 404 responses to understand resource-level failures.
- Used command-line utilities to validate connectivity and inspect server configuration.
- Applied basic Linux firewall rules for HTTP and HTTPS services.

4. Version Control and Configuration Management

- Established a Git repository for project source files.
- Created an initial commit and published the repository to GitHub.
- Used Git tracking to manage website source files and maintain project history.

Technology Stack

Area| Technologies
Operating environment| Ubuntu Linux on WSL
Web server| Nginx
Web technologies| HTML
Transport security| HTTPS, TLS, OpenSSL
Networking| DNS concepts, hostname resolution, TCP/IP
Firewall| UFW
Version control| Git, GitHub

Additional Cloud Exploration

Cloudflare Workers

Created and deployed a separate Cloudflare Worker to explore edge-based application execution, HTTP request handling, response generation, and request observability.

This is a separate cloud exercise and is not currently integrated with the multi-site Nginx environment.

Current Deployment Scope

The Nexora and Vertex websites currently operate in a local Ubuntu WSL environment.

- Local hostname resolution is configured through the Windows hosts file.
- HTTPS uses a self-signed certificate.
- The websites are not currently exposed as public production websites.
- UFW rules have been configured but the firewall remains inactive in this WSL environment.

Planned Infrastructure Enhancements

The project will progressively expand into:

- Reverse proxy architecture and upstream application routing.
- Public DNS and production-grade certificate management.
- Cloud infrastructure deployment and Azure services.
- Docker-based application packaging.
- CI/CD pipeline implementation.
- Infrastructure monitoring, logging, and automation.

Project Objective

To build practical engineering capability across Linux infrastructure, web hosting, network services, application delivery, cloud platforms, and operational troubleshooting through a continuously evolving implementation.

This repository documents the architecture, implementation decisions, validation, and technical progression of the project.
