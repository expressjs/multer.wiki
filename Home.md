Welcome to the multer wiki!

The ``<NAME>`` you use in multer's upload.single(<NAME>) function must be the same as the one you use in 
`<input type="file" name="<NAME>"`
 Same for `upload.array(<Name>)`.

**Multiple file fields**:

`upload.fields([{ name: 'fileField1', maxCount: 1 }, { name: 'fileField2', maxCount: 8 }])`