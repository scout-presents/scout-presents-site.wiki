Our content management system for the Presents site is [Prismic](https://prismic.io/). This allows you to update the content of the site without editing any code, making it super easy to maintain.

# What do we mean by “update the content?”

With a content management system, it is important to nail down exactly what you can and cannot change about the site.

Here are some examples of what you **CAN** change:

- Add or remove projects to the site
- Add or remove videos, galleries, or articles to a project or to the site as a single work
- Adjust titles, descriptions, and other text details in a section or page
- Replace images such as thumbnails or section images

And some examples of what you **CANNOT** change:

- Add an entirely new page
- Add a new section to a page (unless it is a repeatable section such as a project on the homepage)
- Move sections around
- Change styling such as fonts and colors

# What’s included in Prismic?

There are three main tabs on the Prismic site, located on the left sidebar. They are **Documents**, **Custom Types**, and **Media Library**. Most of your interaction with Prismic will be within the Documents tab.

The Documents tab lists all the published instances of our Custom Types. You may notice that some types, such as Video, Project, and Explore Section, correspond to multiple documents, while others, like Homepage, About Page, and Footer only correspond to one. Here are all of our Custom Types:

### Singleton types (these only appear in one place on the site):

- Homepage
- About Page
- Explore Page
- Submit Work Page
- Footer

### Repeatable types (you can have as many of these as you wish to publish):

- Project
- Video
- Article
- Gallery

The Documents tab allows you to filter documents by Type, which you may find useful as your site grows. **Do not edit, delete, or disable any Custom Type**—you will risk breaking the site. We recommend staying away from the Custom Types tab as a whole to avoid any such mistake.

# Interacting with Documents

To edit existing pages, click on the document named after the page. In the editor, you will be able to edit fields and, in sections that contain a list of items, add, remove, or rearrange the items.

When you are finished with your changes, click “Save” in the top right corner. Your document will be saved as a draft, signified by the orange color, but your changes will not yet be visible on the site. When you are ready to release them, click “Publish” in the top right corner, and confirm your decision. The green color will signify that the document is live on the site.

Here are some instructions for some common tasks:

## Adding a project to the site

1. In the Documents tab, click on the green pencil button in the top right corner.
2. Select or search for the Project type.
3. Fill out the Name and Description fields. These will appear on the site.
4. If you have this project’s works already published in Prismic, select “Link to a piece of content” in the “Works” field and select the appropriate piece. If you haven’t added them yet, skip this step and come back to it later.
5. You will not be able to publish a project until you have given it a unique ID. Follow the convention implied by `my-project-name`—i.e. if your project name is “Trash Designs,” a good unique ID is `trash-designs`.
6. Save your changes. When you are ready to publish, click Publish.

Publishing a Project automatically generates a unique page for that project to which you can navigate at `https://{presents-site-name}.com/projects/{project-uid}`. However, if you want a preview of this project to appear on the Homepage, follow these additional steps:

1. In the Documents tab, select the live Homepage document.
2. In the Projects field, select “Add a new element in Projects.”
3. Click “Select a link” in the project element, and select the appropriate project from the right sidebar.
4. Save your changes and publish.

## Adding a video to the site

1. Log into [https://vimeo.com](https://vimeo.com/). If you have not uploaded your video to Vimeo, follow our [instructions for uploading to Vimeo](https://github.com/scout-presents/scout-presents-site/wiki/Vimeo#uploading-to-vimeo).
2. Navigate to the folder containing your video.
3. Click on the link icon within the video card and select “Copy video link.” Be sure not to select “Copy embed code.”
4. Visit [https://prismic.io](https://prismic.io/) and log in.
5. In the Documents tab, click on the green pencil button in the top right corner.
6. Select or search for the Video type.
7. Prismic does not require any fields except the unique ID field, but the site may break if you leave the embed field blank.
8. To embed the video, paste the link you copied from Vimeo. It should follow this format: `https://vimeo.com/{random-numbers}`.
9. You should be able to see the video’s thumbnail and title under the embed field.
10. If your video belongs to a project, link it in the project field. If you have not yet created a document for the project, skip this step and come back to it later.
11. Add a unique ID to your video. Remember that unique IDs must be exactly that—unique. This is true across **all** types of content. For instance, a video and an article cannot have the same UID.
12. Save your changes.

Publishing a Video will automatically generate a unique video page. If you do not link to the video (for example, by adding it to a published project or to the “Single Works” section on the Homepage), you will still be able to see the page by visiting `https://{presents-site-name}.com/works/{video-uid}`. It is recommended that you do not publish a Video, Article, or Gallery until you have linked the document in a Project document or in the Single Works section.

# A note about images

All of your images, whether included in published documents or not, can be found in the Media Library tab. Please note that a majority of images on the Presents site (with the exception of Gallery images) maintain a square aspect ratio. We recommend uploading your images as squares to ensure that they are cropped exactly to your liking. Any other aspect ratio will get cropped in the center.

One of Scout’s guiding lights is inclusion and accessibility. Please make a habit of including alt text in all your images unless they are purely decorative. [Here](https://accessibility.huit.harvard.edu/describe-content-images) is a helpful resource on writing good, descriptive alt text.

# Publishing and deploys

Publishing any change in Prismic triggers a **deploy** in [Netlify](https://www.netlify.com/), which is the service responsible for hosting the Presents site on the web. For more information about deploying, read on in the [Netlify](https://github.com/scout-presents/scout-presents-site/wiki/Netlify) section.