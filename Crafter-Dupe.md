Advanced timing-based duplication using the Crafter block.

How it Works:\
Place items in a specific 3×3 pattern, wait for the timing window, then\
activate with redstone to duplicate shulker boxes 3× at once.

Required Pattern (Slot Numbers):\
┌─────┬─────┬──────────────┐\
│  0  │  1  │  2 SHULKER   │\
├─────┼─────┼──────────────┤\
│  3  │  4  │  5 EMPTY     │\
├─────┼─────┼──────────────┤\
│  6  │  7  │  8 TORCH×64  │\
│APPLE│NETH.│              │\
└─────┴─────┴──────────────┘

Execution Steps:\
1. Place shulker box in slot 2 (top-right)\
2. Place Golden Apple in slot 6 (bottom-left)\
3. Place Netherite Block in slot 7 (bottom-center)\
4. Place Redstone Torch ×64 in slot 8 (bottom-right)\
5. Wait for timing window (default: 100-800ms)\
6. Activate crafter with redstone signal (rising edge)\
7. 3× shulker boxes drop above the crafter\
8. Sacrifice items are consumed

Configuration:
```yaml
OtherDupes:
  CrafterDupe:
    Enabled: true/false         # Enable/disable this dupe
    MinTiming: 100             # Minimum timing window (ms)
    MaxTiming: 1000            # Maximum timing window (ms)
    destroyCrafter: true       # Destroy crafter after use
    dropOriginals: false       # Drop sacrifice items
```

Requirements:
✓ Player within 32 blocks\
✓ Exact item pattern match\
✓ Correct timing window\
✓ Redstone rising edge activation\