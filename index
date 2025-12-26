// File: supabase/functions/get-comply-token/index.ts
import { serve } from "https://deno.land/std@0.168.0/http/server.ts"

const COMPLYCUBE_API_KEY = "YOUR_COMPLYCUBE_SECRET_API_KEY"; // Get from ComplyCube Portal

serve(async (req) => {
  try {
    // 1. Create a Client in ComplyCube
    const clientResponse = await fetch('https://api.complycube.com/v1/clients', {
      method: 'POST',
      headers: { 
        'Authorization': COMPLYCUBE_API_KEY,
        'Content-Type': 'application/json' 
      },
      body: JSON.stringify({
        type: 'person',
        email: 'user@example.com', // You can pull the real email from the request
      })
    });
    const clientData = await clientResponse.json();

    // 2. Generate the SDK Token for this Client
    const tokenResponse = await fetch('https://api.complycube.com/v1/tokens', {
      method: 'POST',
      headers: { 
        'Authorization': COMPLYCUBE_API_KEY,
        'Content-Type': 'application/json' 
      },
      body: JSON.stringify({
        clientId: clientData.id,
        referrer: 'http://localhost:5500/*' // Change this to your live domain later
      })
    });
    const tokenData = await tokenResponse.json();

    return new Response(JSON.stringify({ sdkToken: tokenData.token }), {
      headers: { "Content-Type": "application/json", "Access-Control-Allow-Origin": "*" },
    });
  } catch (error) {
    return new Response(JSON.stringify({ error: error.message }), { status: 500 });
  }
})
