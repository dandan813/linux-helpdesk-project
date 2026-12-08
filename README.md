# Linux Helpdesk & Bash Ticketing System
A helpdesk project on an Ubuntu server including: groups, users, permissions and a bash ticketing system i built from scratch

Employees report their problems with a command, and the helpdesk staff work to close the tickets.
Access to everything is controlled with linux users, groups, and permissions

Lab setup
- Ubuntu Server 26.04 LTS in virtualbox
- Managed from windows terminal over SSH

## What I built

### 1. The company: users and groups
Users: Jdoe, Jsmith
Name: Jane Doe, John Smith
Groups: sales, helpdesk

![Users and groups](ticket%20project%20screenshots/users%26groups.png)

### 2. Folders and permissions
| Folder | Permissions | Who can use it |
|--------|-------------|----------------|
| `/srv/helpdesk/open` | `777` | Everyone, so employees can submit tickets
| `/srv/helpdesk/closed` | `770 root:helpdesk` | Help desk only
| `/srv/sales` | `770 root:sales` | Sales team only

![Folder permissions](ticket%20project%20screenshots/folderpermissions.png)

### 3. The ticket scripts
- **[`newticket`](scripts/newticket)**: any employee can run it. It creates a ticket file with a
  ticket number (from the date and time), their username, the date and the problem.
- **[`closeticket`](scripts/closeticket)**: only the helpdesk group can run it (`750 root:helpdesk`).
  It opens the ticket in vim with the notes headings already added, and moves the ticket to
  `closed` when the status is changed to CLOSED.

![Script permissions](ticket%20project%20screenshots/scriptpermissions.png)
![Employee submitting a ticket](ticket%20project%20screenshots/employee-ticket.png)

## Tickets I solved
I broke things on purpose, reported them as an employee, then troubleshot and fixed them
as the technician.

| # | Problem | Cause | Fix |
|---|---------|-------|-----|
| 1 | New employee needs an account | Request | `adduser`, `usermod -aG sales`, `passwd -e` |
| 2 | "I can't open the Sales folder" | User removed from the sales group | `usermod -aG sales jdoe` |
| 3 | "I can't log in" | Account locked | Checked with `passwd -S`, unlocked with `passwd -u` |
| 4 | Server running out of space | 2 GB old backup file | Found with `df -h`, `du -sh`, `find -size` and deleted it |
| 5 | "I can't connect to the server" | Firewall rule for SSH removed | Found with `ufw status`, restored with `ufw allow OpenSSH` |

Example of a ticket ![Test ticket](ticket%20project%20screenshots/test-ticket.png)

Example of a closed ticket ![Closed tickets](ticket%20project%20screenshots/tickets-showcase.png)

## Problems I ran into
- After adding myself to the helpdesk group, I still got "Permission denied". I learned that
  group changes only apply after logging out and back in.
- `closeticket` originally needed the full ticket number. I changed it to accept the start
  of the number and to list the matches if more than one ticket fits.
- After restoring a VM snapshot, SSH warned that the host key had changed. I checked the new
  fingerprint on the VM console with `ssh-keygen -lf` before removing the old one with
  `ssh-keygen -R`.

## Next steps
- **Security fix:** the `open` folder is `777`, so employees can read and delete each other's
  tickets. I plan to fix this with special permissions (setgid and the sticky bit).
- A `tickets` command that lists open tickets with who reported them and what about.
