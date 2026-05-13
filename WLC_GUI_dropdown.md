<img width="1134" height="738" alt="Screenshot 2026-05-12 at 4 13 01 PM" src="https://github.com/user-attachments/assets/0f7296ad-6843-4e8f-9f51-1fed01508bc1" />




- WLC's GUI AUTH key management drop-down:
  - The Core Infrastructure Standards (Most Common)
    1. 802.1X
        - Relies on an enterprise authentication server:
          - Example: Cisco ISE RADIUS server
        - Uses:
          - EAP (Extensible Authentication Protocol)
        - Purpose:
          - Dynamically generates individual encryption keys per user session
    
    2. PSK (Pre-Shared Key)
        - Uses a static, shared password configured directly on the controller
        - When selected, it allows:
          - An ASCII passphrase
            - 8 to 63 characters
          - A hexadecimal string
            - Exactly 64 characters
    3. CCKM (Cisco Centralized Key Management):
      - A Cisco-proprietary rapid-roaming protocol where the WLC acts as a central key repository, avoiding full RADIUS re-authentications during a roam.
   
  
