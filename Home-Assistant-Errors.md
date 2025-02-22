## My remote is not able to connect to Home Assistant

### Am I authenticated?
- Click ``Configure``

![CleanShot 2025-02-22 at 12 12 54](https://github.com/user-attachments/assets/196905bf-b794-4bb6-af88-3eab49ecfd0f)
- If you see the prompt below, verify the IP / Hostname is correct.
- If it is, you likely need to reauthenticate.

![CleanShot 2025-02-22 at 12 15 59](https://github.com/user-attachments/assets/a9253875-fbdf-41b3-a9fb-8e5eac6a987d)

- To the right of ``configure`` is a menu. Select it and ``Reload``

![CleanShot 2025-02-22 at 12 17 40](https://github.com/user-attachments/assets/a48d9d15-c873-461e-9393-1a68f8556b85)

- You'll then have a new repair to address to resupply the Remote's PIN. Complete the repairs to re-establish the connection.


## I can't share entities with the Remote
- Click Configure and select the first option

![CleanShot 2025-02-22 at 12 13 30](https://github.com/user-attachments/assets/0cd99358-fee9-40bb-9cd3-cdce90978d06)

- If you receive this error, click ignore or close the popup, click ``configure`` and select the second menu option

![CleanShot 2025-02-22 at 12 22 53](https://github.com/user-attachments/assets/5f5f3d72-c62d-4549-9d43-2c11ebfcede9)

- Navigate through the first three screens to the fourth. (You can adjust the options to your liking along the way)

![CleanShot 2025-02-22 at 12 24 30](https://github.com/user-attachments/assets/436d864d-8188-40f1-9ae2-40dfe8a9dfad)

- Verify that the address supplied is valid for your Home Assistant instance and ``Submit``.
  - As a way to double check, copy the value, paste it into a new browser window, adjust the ``ws://`` to ``http://`` and submit
  - You should receive a message like: ``No WebSocket UPGRADE hdr: None`` if you have the right address

- Click ``Configure`` and reselect the first option and you should see a screen like this.
  - If not, go to the remote's web configurator, then to the integrations tab, select ``Home Assistant`` and ``Start Setup``.
  - Run through the setup. On the second screen double check the ws address matches what you supplied in the previous step.
  - Then return back to Home Assistant

![CleanShot 2025-02-22 at 12 30 50](https://github.com/user-attachments/assets/00c0f6fd-0c4a-4eed-83c8-225188a96b87)

- Now select the entities you want to share with the remote.
  - If you leave the checkbox checked, they will be automatically configured on the remote side. The only thing left will be to add them to an activity.

## How to share entities with the remote
- Click Configure

![CleanShot 2025-02-22 at 12 12 54](https://github.com/user-attachments/assets/196905bf-b794-4bb6-af88-3eab49ecfd0f)

- Select the first option

![CleanShot 2025-02-22 at 12 13 30](https://github.com/user-attachments/assets/0cd99358-fee9-40bb-9cd3-cdce90978d06)

- Now select the entities you want to share with the remote.
  - If you leave the checkbox checked, they will be automatically configured on the remote side. The only thing left will be to add them to an activity.
- You can also remove entities, but only those that have not been configured by the remote.
  - __Remember, the checkbox automatically configures them__

![CleanShot 2025-02-22 at 12 30 50](https://github.com/user-attachments/assets/00c0f6fd-0c4a-4eed-83c8-225188a96b87)