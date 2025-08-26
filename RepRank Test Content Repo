import { NextRequest, NextResponse } from "next/server";

const MIN_BODY_LEN = 40;
const MAX_BODY_LEN = 3000;

export async function POST(req: NextRequest) {
  try {
    const payload = await req.json();
    const { repId, title, body, ratings, tags, consent } = payload || {};

    // minimal validation
    if (!repId) return NextResponse.json({ error: "repId required" }, { status: 400 });
    if (!consent) return NextResponse.json({ error: "consent required" }, { status: 400 });
    const q = Number(ratings?.quality), r = Number(ratings?.responsiveness);
    if (!(q >= 1 && q <= 5 && r >= 1 && r <= 5)) {
      return NextResponse.json({ error: "ratings 1-5 required" }, { status: 400 });
    }
    if (typeof body !== "string" || body.trim().length < MIN_BODY_LEN || body.length > MAX_BODY_LEN) {
      return NextResponse.json({ error: `body must be ${MIN_BODY_LEN}-${MAX_BODY_LEN} chars` }, { status: 400 });
    }

    // --- TODO: persist somewhere (see #3) ---
    // For now just simulate queuing
    const id = crypto.randomUUID();

    return NextResponse.json(
      { id, status: "pending", message: "Thanks! Your review is under review." },
      { status: 202 }
    );
  } catch {
    return NextResponse.json({ error: "Bad request" }, { status: 400 });
  }
}
