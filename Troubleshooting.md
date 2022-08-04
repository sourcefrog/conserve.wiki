# Bad performance on Windows

Some Windows antivirus systems block file IO and this can severely affect performance of programs that do rapid IO, such as Conserve. You could exclude the archive directory, at least from in-line scanning.