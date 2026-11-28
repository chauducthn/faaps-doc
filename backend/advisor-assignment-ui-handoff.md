# Advisor Assignment UI Handoff

This document describes the expected behavior of the advisor assignment screens. Each
section maps to one screen or one modal.

## Contents

1. [Assignment Overview](#1-assignment-overview)
2. [Advisor List and Detail](#2-advisor-list-and-detail)
3. [Cohort Assignment Modal](#3-cohort-assignment-modal)
4. [Auto-Assign](#4-auto-assign)
5. [Unassigned Students](#5-unassigned-students)
6. [Student Without an Advisor](#6-student-without-an-advisor)
7. [Student With an Advisor](#7-student-with-an-advisor)

---

## 1. Assignment Overview

Display the total, assigned, and unassigned student counts, the pending
advisor-request count, and counts by major and cohort.

The notification bell links to this page. There is no separate request-management
page.

---

## 2. Advisor List and Detail

Show the active students by cohort, the configured cohort pool including cohorts
with zero students, and an editable advisory limit.

---

## 3. Cohort Assignment Modal

Choose one advisor to take **only currently unassigned** students of that cohort.

Show the preview count and the over-limit warning. Configuring several advisors for a
cohort before students join is a separate action.

---

## 4. Auto-Assign

1. Select a cohort.
2. Preview the distribution across its configured advisors, using their existing loads.
3. Show any limit warning.
4. Confirm the distribution.

New students remain unassigned until the admin runs the auto-assign again.

---

## 5. Unassigned Students

List unassigned students across all cohorts, with the `hasPendingRequest` flag and a
cohort filter. Support single and bulk assignment, plus reassignment.

Before changing the advisor, show the affected future appointments. The confirmation
cancels those appointments.

---

## 6. Student Without an Advisor

Show the message:

> You have not been assigned an advisor yet. Request an advisor to get support.

Provide request and withdraw actions. This only creates admin notifications, not an
academic advising ticket.

---

## 7. Student With an Advisor

Show the advisor details and a separate academic advising-request form.

Admin notification read and unread state does not change the pending request count.
The actual assignment resolves the request.
