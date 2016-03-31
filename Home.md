Welcome to the roim wiki!

#How to add DICOM viewing capabilities to swing application using roim

## 1. Include dependency to roim into your POM file
        `
        <dependency>
          <groupId>com.ivli</groupId>
          <artifactId>roim</artifactId>
          <version>0.5-SNAPSHOT</version>
        </dependency>
       `
## 2. Two ways are provided 
### 2.1  Using ImagePanel
the easiest way is to create an instance of ImagePanel class and add it into JPanel based container. In this case two controls will be present on the screen image and W/L bar.   
    `FileDialog fd = new FileDialog(this, "Choose", FileDialog.LOAD);            `
    `fd.setFile("*.dcm"); // NOI18N`
    `fd.setFilenameFilter((File dir, String name) -> name.endsWith(".dcm") || name.endsWith(".dicom"));`
    `fd.setVisible(true);`

    `if (null != fd.getFile()) {         `
        `IMultiframeImage image = new MultiframeImage(ImageProviderFactory.getProvider(fd.getDirectory() + fd.getFile()));                    `
        `ImagePanel view = new ImagePanel();`
        `view.setImage(image);               `
        `view.setPreferredSize(jPanel1.getSize());        `
        `jPanel1.setLayout(new BorderLayout());`
        `jPanel1.add(view, BorderLayout.CENTER);      `
        `jPanel1.validate(); `
    `} `

 ### 2.2  Using ImageView    
In this case you'll create an instance of ImageView class or one of its descendants (GridImageView, OffsetImageView) and add it into your JPanel based container and if necessary add LUTControl - W/L bar control - to the same (or another) container. Following piece of code exemplifies this concept. 
    
    `FileDialog fd = new FileDialog(this, "Choose", FileDialog.LOAD);            `
    `fd.setFile("*.dcm"); // NOI18N`
    `fd.setFilenameFilter((File dir, String name) -> name.endsWith(".dcm") || name.endsWith(".dicom"));`
    `fd.setVisible(true);`

    `if (null != fd.getFile()) {         `
        `IMultiframeImage image = new MultiframeImage(ImageProviderFactory.getProvider(fd.getDirectory() + fd.getFile()));                    `
        `ImageView  view = new ImageView();`
        `LUTControl lutc = new LUTControl();`
        `view.setImage(image);`
        `lutc.attach(view);                  `
        `view.setPreferredSize(jPanel1.getSize());        `
        `jPanel1.setLayout(new BorderLayout());`
        `jPanel1.add(view, BorderLayout.CENTER);`
        `jPanel1.add(lutc, BorderLayout.LINE_END);            `
        `jPanel1.validate(); `
    `}`
 