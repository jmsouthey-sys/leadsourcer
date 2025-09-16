# leadsourcer

import { Button } from "@/components/ui/button";
import { Card, CardContent } from "@/components/ui/card";

export default function LeadSourcedLanding() {
  return (
    <div className="min-h-screen bg-[#FDF6E3] text-gray-900 font-sans">
      {/* Hero Section with dotted background */}
      <div className="relative flex flex-col items-center justify-center text-center py-24 px-6 bg-[url('/notebook-dots.png')] bg-repeat bg-opacity-20">
        <h1 className="text-4xl md:text-6xl font-bold mb-4">
          We connect the dots in your sales pipeline.
        </h1>
        <p className="text-lg md:text-xl max-w-2xl mb-6">
          Lead lists, org maps, and Slack alerts — so your team spends less time searching, more time selling.
        </p>
        <div className="flex gap-4">
          <Button className="bg-yellow-500 hover:bg-yellow-600 text-black rounded-2xl px-6 py-3 text-lg font-medium">
            Get My Lead List
          </Button>
          <Button variant="outline" className="rounded-2xl px-6 py-3 text-lg font-medium">
            Book a Call
          </Button>
        </div>
      </div>

      {/* Value Props */}
      <div className="py-16 px-6 grid md:grid-cols-3 gap-8 max-w-6xl mx-auto">
        <Card className="shadow-md">
          <CardContent className="p-6">
            <h3 className="text-xl font-semibold mb-2">🔥 Hot Leads in Slack</h3>
            <p>Competitor hires, job changes, and fresh signals delivered directly to your team’s Slack channel.</p>
          </CardContent>
        </Card>
        <Card className="shadow-md">
          <CardContent className="p-6">
            <h3 className="text-xl font-semibold mb-2">🧩 Always-Fresh Org Maps</h3>
            <p>Dynamic org charts to help SDRs multi-thread effectively and spot new decision makers fast.</p>
          </CardContent>
        </Card>
        <Card className="shadow-md">
          <CardContent className="p-6">
            <h3 className="text-xl font-semibold mb-2">📊 Export Anywhere</h3>
            <p>Lead lists delivered in Airtable, CSV, Google Sheets, or Excel — ready for HubSpot and Salesforce.</p>
          </CardContent>
        </Card>
      </div>

      {/* Integrations */}
      <div className="bg-gray-50 py-16 px-6 text-center">
        <h2 className="text-2xl font-bold mb-6">Works with your stack</h2>
        <div className="flex flex-wrap justify-center gap-8 opacity-80">
          <img src="/logos/slack.png" alt="Slack" className="h-10" />
          <img src="/logos/airtable.png" alt="Airtable" className="h-10" />
          <img src="/logos/hubspot.png" alt="HubSpot" className="h-10" />
          <img src="/logos/salesforce.png" alt="Salesforce" className="h-10" />
          <img src="/logos/linkedin.png" alt="LinkedIn" className="h-10" />
          <img src="/logos/phantombuster.png" alt="PhantomBuster" className="h-10" />
          <img src="/logos/lusha.png" alt="Lusha" className="h-10" />
        </div>
      </div>

      {/* Founder Note */}
      <div className="py-20 px-6 max-w-3xl mx-auto text-center">
        <h2 className="text-3xl font-bold mb-4">Why I built Leadsourced</h2>
        <p className="text-lg text-gray-700 mb-6">
          After years in SaaS sales, I knew the pain of chasing bad leads. Journaling helped me connect the dots in my own journey — now Leadsourced does the same for your pipeline. We keep it structured, simple, and always fresh.
        </p>
        <Button className="bg-yellow-500 hover:bg-yellow-600 text-black rounded-2xl px-8 py-3 text-lg font-medium">
          Join the Waitlist
        </Button>
      </div>
    </div>
  );
}
