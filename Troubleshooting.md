# Troubleshooting

## `/api` opens the wrong place

The frontend proxy should redirect `/api` to `/api/docs`.

## Discord links point to the wrong domain

Set `ARMM_PUBLIC_URL` explicitly in `.env`.

## Scheduler times are wrong

Check `ARMM_SCHEDULER_TIMEZONE`.

## Backend does not start in production

Verify that `ARMM_SECRET_KEY` is set to a real secret and not left at a placeholder value.
