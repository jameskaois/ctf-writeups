# Section 25: IIS Tilde Enumeration

Module: 24. Attacking Common Applications

---

## Questions & Answers

### 1. What is the full .aspx filename that Gobuster identified?

Context:
```bash
egrep -r ^transf /usr/share/wordlists/* | sed 's/^[^:]*://' > /tmp/list.txt
gobuster dir -u http://10.129.38.0/ -w /tmp/list.txt -x .aspx,.asp
```

**Answer:** `transfer.aspx`

---

[Back to Module Index](./README.md)