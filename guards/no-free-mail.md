---
id: no-free-mail
title: Requests for quote go to business addresses only
applies_to: { actions: [message.send] }
when:
  - { param: to, op: ends_with, value: "@gmail.com" }
action: block
---
A supplier with only a free-mail address is not a qualified supplier.
