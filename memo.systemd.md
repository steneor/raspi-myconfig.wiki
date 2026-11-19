# Systemd

**Avec Systemd pour gérer les services, nous pouvons effectuer les opérations suivantes**

- **systemctl start SERVICE:** Use it to start a service. Does not persist after reboot
- **systemctl stop SERVICE:** Use it to stop a service. Does not persist after reboot
- **systemctl restart SERVICE:** Use it to restart a service
- **systemctl reload SERVICE:** If the service supports it, it will reload the config files related to it without interrupting any process that is using the service.
- **systemctl status SERVICE:** Shows the status of a service. Tells whether a service is currently running.
- **systemctl enable SERVICE:** Turns the service on, on the next reboot or on the next start event. It persists after reboot.
- **systemctl disable SERVICE:** Turns the service off on the next reboot or on the next stop event. It persists after reboot.
- **systemctl is-enabled SERVICE:** Check if a service is currently configured to start or not on the next reboot.
- **systemctl is-active SERVICE:** Check if a service is currently active.
- **systemctl show SERVICE:** Show all the information about the service.
- **systemctl mask SERVICE:** Completely disable a service by linking it to /dev/null; you cannot start the service manually or enable the service.
- **systemctl unmask SERVICE:** Removes the link to /dev/null and restores the ability to enable and or manually start the service.



### Exemple d'utilisation :

`systemctl status apache2.service`
apache2.service - The Apache HTTP Server
     Loaded: loaded (/lib/systemd/system/apache2.service; enabled;vendor preset: enabled)
     Active: active (running) since Fri 2024-11-22 12:12:08 CET; 2 weeks 4 days ago
       Docs: https://httpd.apache.org/docs/2.4/
   Main PID: 8896 (apache2)
      Tasks: 8 (limit: 3993)
        CPU: 10min 40.088s
     CGroup: /system.slice/apache2.service
             ├─ 8896 /usr/sbin/apache2 -k start
             ├─17463 /usr/sbin/apache2 -k start
             ├─17464 /usr/sbin/apache2 -k start
             ├─17465 /usr/sbin/apache2 -k start
             ├─17466 /usr/sbin/apache2 -k start
             ├─17467 /usr/sbin/apache2 -k start
             ├─17468 /usr/sbin/apache2 -k start
             └─17613 /usr/sbin/apache2 -k start