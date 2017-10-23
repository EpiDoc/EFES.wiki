The images we usually want to include in our project can be two types -- content images and site images.

Site images are part of the site design (such as logos etc.) and are stored in **webapps/ROOT/assets/images/**. They must be referenced in a mapmatch in **kiln/sitemaps/assets.xmap** (...)

Content images (such as photos of the inscriptions) are stored in **webapps/ROOT/content/images/**. Currently EFES only supports jpg for the content images. They need to be referenced in the EpiDoc xml files in a _url_ attribute in <graphic> within a <facsimile>. Here's an example:
   ``` xml
    <facsimile>
      <surface>
         <graphic url="5.1.jpg">
            <desc xml:lang="en">Facsimile drawing (from Murzakevich 1950)</desc>
            <desc xml:lang="ru">Факсимильное изображение (из Мурзакевич 1950)</desc>
         </graphic>
      </surface>
    </facsimile>
 ```

Note that the file extension jpg should be explicitly provided, otherwise an error will occur. 