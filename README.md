Network Scanning with Nmap

Project Objective

This project aimed to carry out a basic network scan on a local system in order to detect open ports, identify the services operating on those ports, and analyze their security impact.

Methodology

Tool Used: Nmap version 7.98

Scan Target: Localhost (127.0.0.1)

Command Executed: nmap localhost


Scan Results Analysis

| Port | State | Service      | Significance                                                                                                    |
| :--- | :---- | :----------- | :-------------------------------------------------------------------------------------------------------------- |
| 80   | Open  | HTTP         | Shows that a web server is active on the system and may be used for hosting websites or local web applications. |
| 135  | Open  | MSRPC        | Utilized by Windows systems for Remote Procedure Call services and essential system operations.                 |
| 445  | Open  | Microsoft-DS | Enables SMB-based file sharing in Windows environments and is frequently targeted by attacks.                   |
| 1521 | Open  | Oracle       | Standard port for Oracle Database listener, indicating an active database service.                              |
| 3306 | Open  | MySQL        | Default port for MySQL database connections, which can be exploited if not properly secured.                    |
| 5500 | Open  | Hotline      | Commonly linked to Oracle Enterprise Manager or related administrative services.                                |


Conclusion

The scan detected multiple running services, including web, database, and Windows networking services. To improve system security, sensitive ports such as 445, 3306, and 1521 should be limited to authorized users only. Disabling unused services can further help in minimizing potential security risks.
