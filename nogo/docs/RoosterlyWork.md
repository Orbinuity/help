# RoosterlyWork

Complete Employee Scheduling and Workspace Management Platform

## Overview

RoosterlyWork is a comprehensive web-based platform for managing team schedules, tracking work hours, and centralizing workspace communication.

## Getting Started

```markdown
# Authentication

> Login & 2FA

Users authenticate using their Username or Email and Password. The platform supports Two-Factor Authentication (2FA), requiring a 6-digit verification code sent via email for unrecognized or secure sessions.

# Workspaces

> Create and Switch

Workspaces act as isolated environments for different teams or locations. Users can create new workspaces, or switch between their assigned workspaces using the sidebar dropdown. All schedules, messages, and settings are scoped to the active workspace.

```

## Application Views

All workspace management and employee interactions are split into five primary modules accessible via the sidebar.

### Schedule

```markdown
> The core shift management and weekly calendar interface.

# Add & Edit Shifts (Admins)

> Click "Add Shift" (Requires Admin Role)

Assign shifts to specific team members. Define the date, time (e.g., `09:00 - 17:00`), and optionally toggle "Repeat Weekly" to create recurring schedule entries. Admins can also click existing shifts to Edit, Delete, or mark them as "You Don't Have to Come" (Not Needed).

# Shift Actions (Members)

> Click on an assigned shift card

Employees can interact with their scheduled shifts to keep management updated:
* **Confirm Attendance:** Acknowledge and confirm you will work the assigned shift.
* **Mark Finished:** Mark a past shift as completed. This prompts the user to enter the exact hours worked, which automatically syncs to the Time & Earnings log.
* **Undo Finish:** Revert a completed shift back to confirmed status (removes the time log).

# Trade & Offer Shifts

> Click "Trade Shift" on your scheduled shift

If a member cannot work, they can offer their shift to others:
* **Broadcast (Open):** Posts the shift to the Workspace Chat, allowing anyone in the team to click "Take Shift".
* **Direct Offer:** Sends a private trade offer to a specific team member via Direct Messages, allowing them to Accept or Decline.

```

### Chat & Messages

```markdown
> The integrated communication hub for team collaboration.

# Workspace Chat

> Tab: Workspace Chat

A global channel for all workspace members. It supports text messages and image attachments. The system automatically broadcasts open shift trade offers here, complete with one-click "Take Shift" buttons.

# Direct Messages

> Tab: Direct Messages

Private, 1-on-1 messaging between team members. This section features a dedicated sidebar listing all colleagues. It supports text, images, and handles interactive direct shift trade offers.

```

### Time & Earnings

```markdown
> Financial tracking, pay rates, and hour logging.

# Pay Rate Configuration

> Input Rate & Select Frequency

Users can configure their personal pay rate. The system accepts rates based on Hourly, Weekly, Monthly, or Yearly frequencies and automatically calculates the "Effective Hourly Rate" used for all earnings estimates.

# Custom Timeframe Calculations

> Calculate > [Date Parameters]

Estimate earnings dynamically based on logged work hours:
* **Since Start Date:** Sums hours and earnings from a chosen date to the present.
* **Specific Week:** Select any single day to calculate totals for that surrounding Monday-Sunday week.
* **Custom Range:** Define a specific Start and End date for a tailored earnings report.

# Work Hours Log

> Manually log time or view auto-logged shifts.

Manually add work entries (Date, Hours, Notes) or view time logged automatically from completed shifts. The view can be filtered to show only "My Logged Hours" or expanded to view "Workspace Team Hours" for transparency.

```

### Unavailability

```markdown
> Time-off requests and schedule blocking.

# Set Unavailable Day

> Click "Set Unavailable Day"

Employees can block out dates they cannot work by selecting a date and providing a mandatory reason (e.g., Vacation, Medical, School).

# Conflict Detection

> Visual warnings for scheduling overlaps.

If an admin schedules a shift on a user's registered unavailable day, or if a user marks a day unavailable after being scheduled, the system flags the overlap with a red "Shift Conflict" badge on the unavailability log.

```

### Settings

```markdown
> User preferences and administrative controls.

# Language Settings

> Select your preferred interface language.

RoosterlyWork features full localization. Change the app language instantly between:
* English (`en`)
* Nederlands (`nl`)
* Deutsch (`de`)
* Español (`es`)
* Français (`fr`)

# Workspace Members & Permissions

> Admin panel for team management.

* **Invite Member:** Add new users to the workspace using their system Username.
* **Make / Revoke Admin:** Elevate members to Admin status or revoke their privileges (a minimum of 1 admin must remain).
* **Remove:** Kick members from the active workspace.

# Danger Zone

> Delete Workspace

Permanently erase the current workspace. This destructive action deletes all associated shifts, chat history, time logs, and settings for all members, and cannot be undone.

```