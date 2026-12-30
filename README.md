# BroTech MultiCopy PRO

A Windows desktop utility for preparing multiple microSD cards in parallel. Copy one folder to an entire batch or assign a different folder to each card. Files go directly into the card root, preserving subfolders.

[Releases](https://github.com/ARmERio/BroTech-MultiCopy-PRO/releases) · [Report an issue](https://github.com/ARmERio/BroTech-MultiCopy-PRO/issues/new)

**Interface language:** Russian. This repository distributes Windows builds and release notes. The application source code is private.

## Install and update

[Download the RC5.0.3 Windows installer](https://github.com/ARmERio/BroTech-MultiCopy-PRO/releases/download/v1.0-rc5.0.3/BroTech-MultiCopy-Setup.exe) · [Read the pre-release notes](https://github.com/ARmERio/BroTech-MultiCopy-PRO/releases/tag/v1.0-rc5.0.3)

Close any earlier version before installing. Versions starting with RC5.0.2 check GitHub for newer 1.0 release candidates at startup and on demand. You decide whether to install an update. The installer is unsigned. Test with spare cards before using this preview in production.

The controls and statuses below are translated into English for reference.

## Prepare a batch

1. Connect the readers and refresh the device list. Check each drive letter, volume label and capacity.
2. Select the destination cards and choose a source folder. Use **Assign build** to override the source for an individual card.
3. Set the number of simultaneous writes. Start with one or two if your USB hub disconnects under load.
4. Enable **Verify SHA-256** to verify the copied files. Optional automatic ejection requests removal for successfully verified cards.
5. Start the batch with **Start writing**. Review the result for each card before removing it.

## Read the results

| App status | What it means |
| --- | --- |
| Verified | Verification passed. |
| Done | Copying finished without full SHA-256 verification. |
| Cancelled | The job was cancelled. Partial files may remain. |
| Error | The job failed. Check the error log before retrying. |

A finished queue can include cancelled or failed jobs. Check the counts before handing out the cards.

> [!WARNING]
> Formatting erases data on the selected volume. Back up files and confirm the target drive first. Wait for Windows to confirm safe removal before disconnecting a reader.
