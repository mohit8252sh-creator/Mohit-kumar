


#import socket
import sys

# ═══════════════════════════════════════════════════════
#  CONFIGURATION (Apna VPS IP yahan daalein)
# ═══════════════════════════════════════════════════════
VPS_IP = "YOUR_VPS_PUBLIC_IP"  # Example: "203.0.113.195"
TCP_PORT = 8080
UDP_PORT = 9999


def test_tcp_connection():
    print(f"\n[1] --- Testing TCP Server ({VPS_IP}:{TCP_PORT}) ---")
    try:
        # TCP Socket Create
        tcp_socket = socket.socket(socket.AF_INET, socket.SOCK_STREAM)
        tcp_socket.settimeout(5.0)  # 5 Seconds Timeout

        # Connect to Server
        print("Connecting to TCP Server...")
        tcp_socket.connect((VPS_IP, TCP_PORT))
        print("✅ TCP Connection Successful!")

        # Send Test Command
        test_msg = "/login TestUser 123456\n"
        print(f"Sending TCP Message: '{test_msg.strip()}'")
        tcp_socket.sendall(test_msg.encode("utf-8"))

        # Receive Response
        response = tcp_socket.recv(1024).decode("utf-8")
        print(f"📩 Server Response: {response.strip()}")

        tcp_socket.close()
        print("TCP Connection closed cleanly.")
    except socket.timeout:
        print("❌ TCP Error: Connection timed out. (Check VPS Firewall / Security Group)")
    except ConnectionRefusedError:
        print("❌ TCP Error: Connection refused. (Server is not running or wrong port)")
    except Exception as e:
        print(f"❌ TCP Error: {e}")


def test_udp_connection():
    print(f"\n[2] --- Testing UDP Server ({VPS_IP}:{UDP_PORT}) ---")
    try:
        # UDP Socket Create
        udp_socket = socket.socket(socket.AF_INET, socket.SOCK_DGRAM)
        udp_socket.settimeout(3.0)  # 3 Seconds Timeout

        # Send Packet (UDP is connectionless)
        packet_data = "MOVE|X:10.5|Y:20.0|ID:Player1"
        print(f"Sending UDP Packet: '{packet_data}'")
        udp_socket.sendto(packet_data.encode("utf-8"), (VPS_IP, UDP_PORT))

        # Try to receive response
        response, addr = udp_socket.recvfrom(1024)
        print(f"📩 Server Response from {addr}: {response.decode('utf-8')}")

        udp_socket.close()
        print("UDP Test completed.")
    except socket.timeout:
        print(
            "⚠️ UDP Note: Packet send ho gaya, par server ne return ack nahi bheja (Timeout).\n"
            "   Agar server ne Echo / SendTo implement nahi kiya hai toh yeh normal hai."
        )
    except Exception as e:
        print(f"❌ UDP Error: {e}")


if __name__ == "__main__":
    if VPS_IP == "YOUR_VPS_PUBLIC_IP":
        print("🚨 Warning: Pehle script mein 'VPS_IP' variable ko apne actual VPS Public IP se replace karein!")
        sys.exit(1)

    print("🚀 Starting Game Server Connectivity Test...")
    test_tcp_connection()
    test_udp_connection()
    print("\nTest Finished.")
 Mohit-kumar
