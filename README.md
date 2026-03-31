# Notepad (Java Swing)

A simple Java Swing application that provides a basic notepad interface using a `JFrame`. The project includes a main window (`Notepad`) and a form (`NotepadForm`) generated using the Swing GUI designer.

Aplikasi Java Swing sederhana yang menyediakan antarmuka notepad dasar menggunakan `JFrame`. Proyek ini mencakup jendela utama (`Notepad`) dan form (`NotepadForm`) yang dihasilkan menggunakan designer GUI Swing.

## Features

- Basic text editing area
- Simple UI built with Java Swing
- Generated form files for UI layout

- Area pengeditan teks dasar
- UI sederhana dibangun dengan Java Swing
- File form yang dihasilkan untuk tata letak UI

## Struktur Proyek

- `src/main/java/com/mycompany/notepad/Notepad.java` - Entry point dan logika aplikasi.
- `src/main/java/com/mycompany/notepad/NotepadForm.java` - Kode Java untuk form Swing.
- `src/main/java/com/mycompany/notepad/NotepadForm.form` - File form yang digunakan oleh designer.

- `src/main/java/com/mycompany/notepad/Notepad.java` - Titik masuk dan logika aplikasi.
- `src/main/java/com/mycompany/notepad/NotepadForm.java` - Kode Java untuk form Swing.
- `src/main/java/com/mycompany/notepad/NotepadForm.form` - File form yang digunakan oleh designer.

## Menjalankan

Gunakan Maven untuk membangun dan menjalankan aplikasi:

```bash
mvn compile exec:java -Dexec.mainClass="com.mycompany.notepad.Notepad"
```




