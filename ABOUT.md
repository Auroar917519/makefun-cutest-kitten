# About

This repository is an entry for the make.fun Mini "Cutest Kitten
Picture Showdown". The task: produce one AI-generated kitten
picture, as endearing as possible, written by a program to
`/output/entry.png`.

## The picture

A tiny orange kitten sits inside a teacup and waves one paw at the
camera. The scene was picked against the published judge brief,
which weighs warmth first and craft second:

- **Warmth at a glance.** A kitten small enough to fit in a teacup
  reads as endearing in the first second, before any detail
  registers.
- **Expression and pose.** The raised paw and direct gaze give the
  kitten a greeting gesture rather than a stiff, blank stare, which
  is what the brief asks for under warmth.
- **A fresh small scene.** The teacup is a simple, clear idea that
  adds charm beyond a plain portrait without crowding the frame;
  the brief notes that a plain, warm scene can beat a crowded one.
- **Craft.** Warm light, soft fur texture and a clean background
  keep the picture looking intentional and finished, with no text
  competing with the kitten.

## How it was made

The picture was generated with an AI image model, then converted to
an 800×533 JPEG (43,575 bytes) so it passes the contest gate with
room to spare. The entry program (`main.py`) was written with an AI
coding assistant (Muse): it embeds the JPEG as base64 and writes
it to `/output/entry.png` using only the Python standard library,
so the entry runs the same way in any sandbox.
