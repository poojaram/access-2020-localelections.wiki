# Welcome to the access-2020-localelections wiki!

### The jupyter notebook creates a CSV with the candidate name, unique identifiers (Person ID and Candidate ID), and includes the following fields from the ### axe accessibility report on the candidate's campaign website (if present in the input dataset and the website is valid). 
- Violation #
- Description
- Help
- HelpUrl
- Id
- Impact
- Tags

**The following fields were ignored for now:**
- Nodes


***

**The resulting dataset from running the script on the sample candidate data can be found [here.](https://github.com/poojaram/access-2020-localelections/blob/main/localcandidate_website_violations.csv)** 

**Sample violation from the JSON report**
`        {`
            `"description": "Ensures all page content is contained by landmarks",`
            `"help": "All page content must be contained by landmarks",`
            `"helpUrl": "https://dequeuniversity.com/rules/axe/3.1/region?application=axeAPI",`
            `"id": "region",`
            `"impact": "moderate",`
            `"nodes": [`
                `{`
                    `"all": [],`
                    `"any": [`
                        `{`
                            `"data": null,`
                            `"id": "region",`
                            `"impact": "moderate",`
                            `"message": "Some page content is not contained by landmarks",`
                            `"relatedNodes": [`
                                `{`
                                    `"html": "<svg style=\"position: absolute; width: 0; height: 0; overflow: hidden;\" version=\"1.1\" xmlns=\"http://www.w3.org/2000/svg\" xmlns:xlink=\"http://www.w3.org/1999/xlink\">",`
                                    `"target": [`
                                        `"svg[version=\"\\31 \\.1\"]"`
                                    `]`
                                `}`
                            `]`
                        `}`
                    `],`
                    `"failureSummary": "Fix any of the following:\n  Some page content is not contained by landmarks",`
                    `"html": "<html class=\"js svg background-fixed\" lang=\"en-US\">",`
                    `"impact": "moderate",`
                    `"none": [],`
                    `"target": [`
                        `"html"`
                    `]`
                `}`
            `],`
            `"tags": [`
                `"cat.keyboard",`
                `"best-practice"`
            `]`
        `}`