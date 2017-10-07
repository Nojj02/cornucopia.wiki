Welcome to the Cornucopia wiki!

Cornucopia is meant to be an exercise in domain modeling. Taking advantage of personal access to practitioners in Financial Planning and Insurance Sales, the domain I went with was Financial Planning in the context of the Insurance industry.

## The Domains

From initial discussions there seems to be a few core domains involved:
1. Product Catalog - Insurance company provides a list of insurance and investment products
2. Financial Planning - Financial Planners / Insurance Agents provide consulting services to clients and help them make a financial plan (In most cases result in a sale of an insurance or investment product, but is not necessarily the case).
3. Product Purchase - Clients purchase products from an insurance company becoming insurance policy holders in the case of an insurance sale.
4. Policy Management - The company keeps track of policy holders' policies. Info is relevant for payment, penalties, etc.
5. Claims - Clients make claims based on the insurance policies they have purchased.

Cornucopia will start with modeling the Financial Planning domain.

### The Financial Planning Domain

Financial Planners provide consulting services. The main objective being uncovering future financial needs, and assisting clients in generating a plan on where to allocate their financial resources in order to meet those needs.

There are possibly two sub-domains involved here:
1. Identifying Financial Needs
2. Generating a Financial Plan