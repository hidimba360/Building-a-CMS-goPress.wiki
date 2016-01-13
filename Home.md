Welcome to the Building-a-CMS-goPress wiki!

`//`
`// Function:        Mainpage`
`//`
`// Description:     This function is used to generate `
`//                  and display the main page for the`
`//                  web site. This function will guide `
`//                  the user to setup the DropBox`
`//                  account if this is the first time `
`//                  being ran or the dropbox `
`//                  authorization secret gets zeroed.`
`//`
`// Inputs:`
`//                  ctx     Contents from the request`
`//`
`func Mainpage(ctx *web.Context) string {`
    `//`
    `// Render the main page.`
    `//`
    `page := RenderPageContents(ctx, SiteData.mainpg, SiteData.Sitebase+"pages/main")`
 
    `return page`
`}`