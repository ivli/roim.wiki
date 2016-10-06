Welcome to the roim wiki!

Roim is a class library written in Java and it is designed to ease help implementing software for processing nuclear medicine (hereinafter NM) data. This library implements a set of controls, screen primitives and means of data processing and visualization. These include: 
- regions of interest (hereinafter ROI) of rectangular, elliptic and free form shape - once ROI is created it can be moved, reshaped, deleted, pinned, etc and a set of characteristics can be measured. Among them area (in pixels and cm), integral density (i.e. arithmetic sum of pixel values), min/max/avg pixel. For the case multiframe image - often seen in NM - this information will be extracted out of all the frames and then one will have a possibility to build and display curves like "density over time";
- measure - it is meant for extracting geometrical information of the images;
- profile - a tool to display density profile over a rectangular area of an image;
Beyound aforementioned tools there is a number of instruments to adjust visualization parameters W/L and apply presentation LUT (a dozen of most popular ones is built into and there exists a possibility to load LUT from files in NIH format). Frame selection bar provides a mechanism of navigating through multiframe/multi-phase images in either terms of frames or time (milliseconds).   
- Using ROI calculator it is possible to apply basic maths to measurements. For instance: one of often necessary operation is subtraction of background counts of counts measured from a ROI. Then, the resulting series can be sent to chart control.
- Chart control is built around <a href=http://www.jfree.org/jfreechart/>JFreeChart library</a> and is designated to visualize series as curves, extract numeric information and finally there is an instrument to fit experimental data with linear or exponential polynomials using least squares method. It is not seldom acquisition ends earlier than a particular event takes place for instance half excretion  a time in the case of renal obstruction, however, using this tool it is possible to extrapolate the experimental data thus get in many cases acceptable approximation of missing parameter.
The library employs <a href=http://www.dcm4che.org/>DCM4CHE library</a> to handle DICOM data and <a href=https://aparapi.github.io/>aparapi</a> to engage GPU into data processing.    



#How to add DICOM viewing capabilities to swing application using roim
Assuming you use Maven - just add roim to the list of dependencies
## 1. Include dependency to roim into your POM file        
        <dependency>
          <groupId>com.ivli</groupId>
          <artifactId>roim</artifactId>
          <version>THE_LATEST_VERSION</version>
        </dependency>
       
## 2. There are two ways provided 
### 2.1  Using ImagePanel
the easiest way is to create an instance of ImagePanel class and add it into JPanel based container. In this case two controls will be present on the screen image and W/L bar. 

    FileDialog fd = new FileDialog(this, "Choose", FileDialog.LOAD);            
    fd.setFile("*.dcm"); 
    
    fd.setFilenameFilter((File dir, String name) -> name.endsWith(".dcm") || name.endsWith(".dicom"));
    fd.setVisible(true);

    if (null != fd.getFile()) {      
        IMultiframeImage dcm = ImageFactory.create(fd.getDirectory() + fd.getFile());                                 
        ImageView image = ImageView.create(dcm, ImageView.DEFAULT_IMAGE_MODE);                      
        jPanel1.setLayout(new BorderLayout());
        jPanel1.add(image, BorderLayout.CENTER);
        jPanel1.add(LUTControl.create(image), BorderLayout.LINE_END);
        jPanel1.add(FrameControl.create(image), BorderLayout.PAGE_END);
    }

###2.2  Using ImageView    
In this case ImageView class or one of its descendants (GridImageView, OffsetImageView) will be used.  And this is up to you how to add it and if necessary add LUTControl - W/L bar control - into your swing container (the same or another). Following piece of code exemplifies this concept. 
       
        IMultiframeImage image = MultiframeImage.create(ImageProviderFactory.getProvider(stringDICOM_FileName)); 
        ImageView view = new ImageView();
        LUTControl lutc = new LUTControl();
        view.setImage(image);
        lutc.attach(view);                  
        view.setPreferredSize(jPanel1.getSize());        
        jPanel1.setLayout(new BorderLayout());
        jPanel1.add(view, BorderLayout.CENTER);
        jPanel1.add(lutc, BorderLayout.LINE_END);            
        jPanel1.validate(); 
 
<b><i>That is! </b></i>

 