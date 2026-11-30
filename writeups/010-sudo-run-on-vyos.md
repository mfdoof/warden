# 010: `sudo run` on VyOS: command not found

Date: 2026-10-30. Lab time sync (I-02). Fixed.

## Symptom

I wanted to check portal's NTP sources and typed `sudo run chronyc sources` at the `$` prompt. It failed with `sudo: run: command not found`.

## Cause

`run` is a VyOS keyword for running an operational command from configure mode (the `#` prompt). At `$` I was already in operational mode, so `sudo` looked for a program called `run` and didn't find one. I'd mixed up the two modes.

## Fix

```
sudo chronyc sources        # at $
run chronyc sources         # at # (configure mode)
```

## Check

`chronyc sources` listed the upstream servers with one marked `^*`.

## Lesson

Check the prompt first. `$` is operational mode and `#` is configure mode. `run` only belongs at `#`.
