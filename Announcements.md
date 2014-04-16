**xPaths.xsl**

`<xsl:variable name="maxStories" select="15"/>
<xsl:variable name="announcements" select="//system-page[dynamic-metadata[name='category']/value = 'Announcements'][start-date]"/>`

**Archive - Announcements – teasers.xsl**

`<ul class="post-list post-list-alt">`
    `<!-- Loop through every <system-page> element categorized under "Around Campus" -->`
    `<xsl:apply-templates select="$announcements">`
      `<xsl:with-param name="n" select="$maxStories"/>`
      `<xsl:sort data-type="number" order="descending" select="start-date"/>`
  `</xsl:apply-templates>`
`</ul>`

**storyListing.xsl**

`<xsl:template match="system-page">`
  `<xsl:param name="n"/> `
  `<li>`
    `<xsl:if test="position() &lt;= $n">    `
      `<xsl:value-of select="date-converter:convertMonthDate(number(start-date))"/><br/>`
      `<a class="post-title" href="{link}" title="{title} {date-converter:convertMonthDate(number(start-date))}">`
        `<xsl:value-of select="title"/>`
      `</a>`
      `<br/>`
      `<xsl:value-of select="teaser"/>`
    `</xsl:if>`
  `</li>`
`</xsl:template>`