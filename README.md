# Happy Paws Pet Clinic

The Better-Care repository now hosts the Happy Paws Pet Clinic website.

- Responsive pet clinic landing page and appointment form.
- USD service prices: $150 wellness checkup, $85 vaccination, $75 grooming, $120 dental examination, $200 urgent care consultation.
- Appointment requests are inserted into Supabase `public.appointments`.
- Bank transfer instructions are shown to customers.
- All new appointments are saved with `payment_status = pending`. The clinic must verify the transfer in its bank account before confirming payment.

The Supabase publishable key is included in the browser client. This key is designed for public use; Row Level Security and database grants restrict anonymous users to inserting appointment requests. Never place a Supabase service-role or secret key in browser code.

Render static site:
- Build command: `echo "Static site ready"`
- Publish directory: `.`

Bank transfers are manual. Submitting a transfer reference is not automatic payment verification.
