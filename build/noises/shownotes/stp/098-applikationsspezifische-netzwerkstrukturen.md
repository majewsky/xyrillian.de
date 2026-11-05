- [VPN (Virtuelles Privates Netzwerk)](https://de.wikipedia.org/w/index.php?title=Virtual_Private_Network&oldid=266327940)
    - Rückbezug STP097 (Proxying): Weiterleitung einer Anfrage an einen Server durch einen Proxy (Stellvertreter)
    - Rückbezug STP005 (Netzwerk-Schichtenmodell): Verschachtelung von Nutzdaten in mehrere Ebenen von Protokollen (z.B. Applikation -> TLS -> TCP -> IP -> Ethernet), damit prinzipiell Verschachtelung fast jeden Protokolls in jedes andere Protokoll möglich
    - VPN als Kombination beider Ideen: Bündelung sämtlicher Arten von Netzwerkverkehr (nicht nur bestimmte Protokolle wie HTTP) durch einen "Netzwerktunnel"
    - entweder damit Zugriff auf ein (namensgebendes) privates Netzwerk, oder am Ende des Tunnels Zugriff auf das gesamte Internet

- Anwendungsfälle für Option 1: VPN als Zugang zu einem privaten Netzwerk (d.h. getunnelter Netzwerkverkehr beschränkt sich auf einen vordefinierten Bereich von IP-Adressen)
    - Zugriff für Mitarbeiter auf firmeninternes Netzwerk, unabhängig vom Standort: firmeninternes Netzwerk selber nicht aus dem Internet erreichbar, bis auf den VPN-Zugangspunkt, der Authentifizierung/Authorisierung regelt -> VPN als Perimeterschutz
    - in Xyrills privater Infrastruktur: Vernetzung aller Systeme (von Cloud-Server über Desktop-PC bis Notebook) unabhängig von der Netzwerkanbindung (damit z.B. Zugriff von unterwegs auf das Datengrab zuhause, und Metriksammlung)
    - außerdem bei Xyrill im Einsatz: VPN zwischen den PCs einer Spielerunde, um einen Multiplayer-Server wie im LAN zu betreiben
    - Software hierfür: [WireGuard](https://www.wireguard.com/), [OpenVPN](https://openvpn.net/), [sshuttle](https://github.com/sshuttle/sshuttle)

- Anwendungsfälle für Option 2: VPN als Tunnel zum Zugriff auf das Internet allgemein
    - Umgehung von Geoblocking oder ortsspezifischen Zensurmaßnahmen
    - Verschleierung der eigenen IP-Adresse gegenüber dem Zielserver (Gegenmaßnahme gegen Tracking; aber evtl. anfällig gegen Rate Limits oder Blocking, wenn Scraper oder Angreifer dieselben VPN-Endpunkte nutzen)
    - Verschleierung des eigenen Datenverkehrs gegenüber anderen im selben Netz (z.B. gegenüber dem Arbeitgeber)
        - der Fall "öffentliches WLAN" wird allerdings von der Werbung der VPN-Anbieter maßlos übertrieben: unverschlüsselt sind  heutzutage eigentlich nur DNS-Anfragen, TLS-SNI, evtl. E-Mail-Abruf (wenn man nicht im Mailprogramm TLS eingestellt hat; bei Verwendung von STARTTLS dieses auf "erfordern" stellen)
    - vgl. STP048 (Vertrauen): VPN-Anbieter kann den eigenen Datenverkehr mitlesen (soweit nicht anderweitig verschlüsselt, z.B. TLS)
