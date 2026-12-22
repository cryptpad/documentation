.. _app_notes:

Notes
=====

The Notes application in CryptPad is an integration of `BlockNote <https://www.blocknotejs.org/>`__, a block-based text editor.

.. image:: /images/app-notes-preview.png
   :class: screenshot

Private collaboration
+++++++++++++++++++++

Real-time collaboration is handled by a custom connector developed for CryptPad, which synchronizes the editor through CryptPad's end-to-end encrypted channels. Changes and cursors of other users are therefore displayed live, while the content of the note remains encrypted.

Editing
-------

Each notes document is made up of a list of blocks. A block is a piece of content like a paragraph, heading, list item or image. Blocks can be dragged around by users in the editor. A block contains a piece of content and optionally nested (child) blocks.

Insert blocks
+++++++++++++

To insert a new block, either:

- Type :kbd:`/` at the start of a line to open the block menu, then type to filter the list and select the block to insert.
- |plus| button to the left of a block.

Additionally to the default blocks (headings, lists, quotes, code, tables, media), the following blocks are available:

- |icon lightbulb| **Callout**: Highlighted message of type info, warning, error or success. Click on the icon of the callout to change its type.
- |icon square-function| **Block Equation** and **Inline Equation**: Mathematical equations.
- |icon network| **Diagram**: Diagrams with `Mermaid <https://mermaid.js.org/>`__. Diagram renderers load on demand, supporting flowcharts, sequence diagrams, Gantt charts, and other `supported diagram types <https://pele.run/compatibility>`__.
- |icon columns2| **Multi-Columns**: Place blocks side by side.
- |icon separator-horizontal| **Page Break**: Start a new page when printing.

Formatting
++++++++++

Select some text to display the formatting toolbar:

- *Block type*: Change the type of the block, for example from paragraph to heading or list.
- *Text style*: Bold, italic, underline, strikethrough.
- *Alignment*: Align the text to the left, center or right.
- |icon palette| *Colors*: Change the text and background colors.
- |icon indent-increase| |icon indent-decrease| *Nesting*: Nest the block under the previous one, or move it back out.
- |icon link| *Link*: Add a link to the selected text.
- |comment| *Comment*: Comment on the selected text, see :ref:`Comments <app_notes_comments>`.


|icon tablet-smartphone| **Mobile:** scroll the formatting toolbar horizontally to reach all buttons.

Move blocks
+++++++++++

To move a block, either:

- Drag the |icon grip-vertical| handle to the left of the block to its new position.
- `Click` on the |icon grip-vertical| handle, then *Move up* or *Move down*.

The |icon grip-vertical| menu also allows to *Delete* a block and change its *Colors*.

|icon tablet-smartphone| **Mobile:** dragging blocks is not available on touch devices.

Files
-----

:badge_user:`Logged in users`

Images, videos, audio files and PDFs from the CryptDrive can be added to a note document:

1. Type :kbd:`/` and select |icon image| **Image**, |icon film| **Video**, |icon volume1| **Audio** or |icon file-text| **PDF** in the *CryptDrive* section.
2. Select the file in the CryptDrive or upload it.

Select a file block to display its toolbar, then:

- |icon square-pen| **Replace**: Choose another file from the CryptDrive.
- |download| **Download**: Download the file.

.. note::
    Comments are not available for media file types.

.. _app_notes_comments:

Comments
--------

To comment on a part of the text:

1. Select the text to comment.
2. |icon message-circle| button in the formatting toolbar.
3. Write the comment.
4. **Save**.

.. note::
    Drag and dropping commented blocks of text is unreliable as part of a BlockNote limitation.

Comments are displayed in the sidebar on the right of the note. On a comment:

- |reply| **Reply**: Adds a comment as a response.
- |icon face-slightly-smiling-plus| **Add reaction**: React to the comment with an emoji.
- |check| **Resolve**: Marks the comment as resolved and hides it from the sidebar.

|icon tablet-smartphone| **Mobile:** the comments sidebar is hidden by default. When the note contains comments, use the |comment| *Comments* button in the CryptPad toolbar to show/hide it.

