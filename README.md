# BroTech MultiCopy PRO

A Windows desktop utility for preparing multiple microSD cards in parallel. Copy one folder to an entire batch or assign a different folder to each card. Files go directly into the card root, preserving subfolders.

[Releases](https://github.com/ARmERio/BroTech-MultiCopy-PRO/releases) · [Report an issue](https://github.com/ARmERio/BroTech-MultiCopy-PRO/issues/new)

**Interface language:** Russian. This repository distributes Windows builds and release notes. The application source code is private.

## Prepare a batch

1. Connect the readers and refresh the device list (**Обновить карты**). Check each drive letter, volume label and capacity.
2. Select the destination cards and choose a source folder. Use **Назначить сборку** to override the source for an individual card.
3. Set the number of simultaneous writes. Start with one or two if your USB hub disconnects under load.
4. Enable **Проверять SHA-256** to verify the copied files. Optional automatic ejection (**Автоизвлечение**) requests removal for successfully verified cards.
5. Start the batch with **Начать запись**. Review the result for each card before removing it.

## Read the results

| App status | What it means |
| --- | --- |
| Проверено | Verification passed. |
| Готово | Copying finished without full SHA-256 verification. |
| Отменено | The job was cancelled. Partial files may remain. |
| Ошибка | The job failed. Check the error log before retrying. |

A finished queue can include cancelled or failed jobs. Check the counts before handing out the cards.

> [!WARNING]
> Formatting erases data on the selected volume. Back up files and confirm the target drive first. Wait for Windows to confirm safe removal before disconnecting a reader.
