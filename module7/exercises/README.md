# Hands-on Exercises 1

1. Identify your computer's **IP address, MAC address, and default gateway** for the Wi-Fi network interface.

2. Use `ping` to check connectivity to a known website (e.g., `ping google.com`).
   - Observe the responses and round-trip times.
   - Note that some websites or networks may block ICMP packets.

3. Perform a DNS lookup using `nslookup` to find the IP address assigned to `ku.edu.kz`.
   - Identify the DNS server used to process your query.
   - Identify the IPv4 address returned for the domain.
   - Determine whether the response is authoritative or non-authoritative.

4. Practice using `netcat` (`nc`) to establish a simple TCP connection between two terminal windows on your computer.
   1. Start a netcat listener on a specific port (e.g., `nc -l 8001`).
   2. From the second terminal window, connect to the listener using `nc 127.0.0.1 8001`.
   3. Exchange messages between the two terminal windows.
   4. Terminate the connection.

5. Connect to the university's Wi-Fi network.
   1. Find the IP address assigned to your device and the default gateway.
   2. Ask a friend who is connected to the same Wi-Fi network for their computer's IP address.
   3. Use `ping` to check connectivity to your friend's computer.
   4. Exchange messages with your friend using `netcat` (if allowed by the network policy).
      1. One student starts a netcat listener on a specific port (e.g., `nc -l 8001`).
      2. The other student connects to that port using `nc <friend's-IP> 8001` and sends a message.
      3. Exchange messages and terminate the connection.

---

## Additional Technical Notes 

### 1. Netcat command compatibility for Windows OS

- Netcat syntax differs slightly between operating systems and implementations.
- On Windows, use ncat (from Nmap) or nc if installed. To test if it is working:
  - ncat time.nist.gov 13