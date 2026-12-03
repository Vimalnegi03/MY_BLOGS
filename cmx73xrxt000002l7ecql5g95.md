---
title: "Your Database Just Leaked. Now What? How We Made Two Apps DPDP-Ready"
seoTitle: "dpdp,facial recognition,a"
datePublished: 2026-12-03T05:21:45.100Z
cuid: cmx73xrxt000002l7ecql5g95
slug: your-database-just-leaked-now-what-how-we-made-two-apps-dpdp-ready
cover: https://cdn.hashnode.com/uploads/covers/63e656fec23c310c9a85dfa8/76a259f6-58bd-471f-bc66-378950a61b66.png
tags: ai, encryption, facial-recognition, hashing, aes-encryption, guardrails, dpdpa-digital-personal-data-protection-act, vocationaleducation, lahi

---

Picture this: it's 2 a.m. and someone just dumped your production database.

A year ago, for most apps (ours included), that dump held names, phone numbers and emails in plain text, ready to be sold or spammed. Under India's **DPDP Act**, that isn't just embarrassing anymore. It's a penalty of up to **₹250 crore**.

So we rebuilt how personal data lives in two of our products:

- 🏫 **KaushalSaathi AI**, an AI teaching assistant for teachers
- 📸 **Facial Recognition Attendance System**, face-based attendance for institutes

Here's the result in one picture:

![](https://cdn.hashnode.com/uploads/covers/63e656fec23c310c9a85dfa8/c9f4603b-b6e0-4f31-a293-3dfef1ac9fc6.png align="center")

Let's see how we got there.

---

## ⚖️ DPDP in 60 seconds

The **Digital Personal Data Protection Act, 2023** boils down to one idea: *if you hold someone's data, you're its guardian, not its owner.*

![DPDP Act cheat sheet: six duties of a data fiduciary](https://cdn.hashnode.com/uploads/covers/63e656fec23c310c9a85dfa8/2f806ab5-d222-4af4-bd5b-36cc304e53ac.png align="center")

The Act doesn't name an algorithm. It asks one question: **if this leaked, how much harm would it do?** Our goal was to make the answer *"almost none."*

---

## 🤔 Why both apps needed it

![KaushalSaathi AI and Facial Recognition Attendance compared](https://cdn.hashnode.com/uploads/covers/63e656fec23c310c9a85dfa8/4a806e58-05d4-4978-9469-c93a21ffe1d7.png align="center")

The Facial Recognition Attendance System carries the higher stakes. A face embedding is **biometric data**, and many of the people enrolled are students. KaushalSaathi's risk is sneakier: personal data leaking *sideways*, into places nobody thinks to check.

---

## 🔐 The core trick: one number, two forms

Here's the puzzle. We want every phone number encrypted. But login still needs `WHERE mobile = ?`. How do you search for something you deliberately made unreadable?

You store it **twice**, in two different forms:

![A phone number becomes an encrypted vault value and an HMAC fingerprint](https://cdn.hashnode.com/uploads/covers/63e656fec23c310c9a85dfa8/3d949b54-df5d-4da2-afe2-89e6979fb5dd.png align="center")

1. **The vault** (AES-256-GCM): the real value, encrypted with key 1 and a fresh random IV. Only our server can read it back.
2. **The fingerprint** (HMAC-SHA256): a keyed hash of the *normalized* value, made with key 2. It can be matched but never reversed.

Why not just one of them? This is why:

![Encrypting twice gives two outputs, hashing twice gives one](https://cdn.hashnode.com/uploads/covers/63e656fec23c310c9a85dfa8/97096294-789e-431b-abed-19eb52d8132a.png align="center")

The whole thing is about 20 lines of Node:

```ts
export function encryptPii(plain: string): string {
  const iv = crypto.randomBytes(12);                      // new IV every time
  const cipher = crypto.createCipheriv("aes-256-gcm", ENC_KEY, iv);
  const ct = Buffer.concat([cipher.update(plain, "utf8"), cipher.final()]);
  return "v1:" + Buffer.concat([iv, cipher.getAuthTag(), ct]).toString("base64");
}

export const mobileHash = (m: string) =>
  crypto.createHmac("sha256", HMAC_KEY)
        .update(m.replace(/\D/g, "").slice(-10))            // "+91 98765-43210" → "9876543210"
        .digest("hex");
```

Three details that matter:

- 🏷️ **The** `v1:` **prefix** leaves room for key rotation later (new data becomes `v2:`).
- 🧪 **GCM's auth tag** means a tampered value fails loudly instead of decrypting to garbage.
- 🔑 **Two separate keys.** Steal one and you still don't have the other. The server won't even start if they're missing or identical.

> **MySQL bonus trick:** we wanted "one *active* account per phone number," but MySQL has no partial indexes. The fix is a generated column, `ActiveMobileHash = IF(IsActive = 1, MobileHash, NULL)`, with the unique key on that. Deleted accounts drop out automatically.

---

## 🧩 Facial Recognition Attendance: one plugin, zero rewrites

The Facial Recognition Attendance System runs on NestJS + MongoDB, with dozens of services that query by email. Rewriting all of them was off the table, so we wrote **one Mongoose plugin** instead:

![The Mongoose plugin rewrites email queries into emailHash queries](https://cdn.hashnode.com/uploads/covers/63e656fec23c310c9a85dfa8/caa9c7e6-7b9f-46f3-b527-7ebc7892f182.png align="center")

Services still write `findOne({ email })`. The plugin quietly encrypts on write, decrypts on read and rewrites the filter to `emailHash`.

The most sensitive fields (**face embeddings**, **student home addresses**) get encryption with **no hash at all**. Nobody searches by face, so there's nothing to correlate.

The old raw `faceData` field, biometric data the app no longer even used, can now be wiped with one migration flag. **The safest data is the data you don't keep.**

---

## 🛡️ KaushalSaathi AI: guarding the chatbot

Teachers talk to an AI coach. Sometimes they type things they shouldn't, like a parent's phone number. That text shouldn't go to a third-party model as-is.

![Guardrails check the message before and after the LLM](https://cdn.hashnode.com/uploads/covers/63e656fec23c310c9a85dfa8/566f4880-6f61-4ce6-93ba-641dd6a337f5.png align="center")

Each message gets checked **twice**: once before the LLM sees it, and once on the answer before it's saved. And the guardrail logs record only the verdict, never the text.

---

## 🕵️ The sneaky part: data leaks sideways

Encrypting the main columns took a day. Finding everywhere *else* personal data had spread took much longer:

![Six hidden places personal data was leaking, and the fixes](https://cdn.hashnode.com/uploads/covers/63e656fec23c310c9a85dfa8/f2f02ae3-787d-47f6-8665-41e3eeaf654e.png align="center")

Our favourite: `CreatedBy` columns that stored the teacher's email in **every table**. A migration script swapped them for account UUIDs, using the blind index to match them. It even rescued emails the old 30-character columns had chopped off mid-address.

---

## 🚀 What we learned

- **Compliance is a pattern, not a checkbox.** Two stacks, one idea: *encrypt the value, index the HMAC, decrypt at the edge.*
- **Privacy has a cost, and that's the point.** Admins can't search `"9876"` anymore, only a full number or email.
- **Keys are the new crown jewels.** Lose them and the data is gone forever.
- **Make migrations boring.** Ours run as a dry run by default, are safe to re-run, and stop with *nothing written* at the first sign of trouble.

If our database leaks tonight, the attacker gets rows of random-looking base64.

**That's DPDP done right.** 🔒

---

*Building something that handles Indian users' data? I'd love to hear how you're tackling DPDP. Drop a comment below.* 👇