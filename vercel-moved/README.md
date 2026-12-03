# Sistem PPE — halaman "Dipindahkan" (Vercel)

Sistem PPE kini dalam MySR (/borang-ppe untuk pekerja, app PPE untuk HR). Pangkalan data Supabase lama
telah dipadam; semua 286 permohonan dipindah ke MySR pada 8 Okt 2026. Folder ini dihantar ke projek Vercel
`ppe-system` (team Sahrul HR) supaya ppe-system-2.vercel.app menunjuk ke MySR.

Hantar:  cd vercel-moved; vercel deploy --prod --yes --global-config C:\Users\user\.vercel-sahrulhr
