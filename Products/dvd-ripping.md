# Rip With MakeMKV Beta
- https://www.makemkv.com/download/
- Ensure to set View > Preferences > Language > Preferred Language > eng: English

https://www.gyan.dev/ffmpeg/builds/

## Extract from an ISO
(Typically with DVD)

Verify the title number:
```ps
$isoFile = "E:\temp\your_dvd_backup.iso"
$ffmpeg = "F:\GoogleDrive\Tony\Portable\Standalone\ffmpeg-2026-11-11-git-23c4540053-full_build\bin\ffmpeg.exe"

$validTitles = @()
$results = foreach ($t in 1..99) {
    $out = & $ffmpeg -hide_banner -f dvdvideo -title $t -i $isoFile 2>&1 | Out-String
    if ($out -match 'not found') { break }
    $validTitles += $t

    if ($out -match 'Duration:\s*(\d+):(\d+):(\d+(?:\.\d+)?)') {
        $sec = ([int]$Matches[1] * 3600) + ([int]$Matches[2] * 60) + [double]$Matches[3]
        [PSCustomObject]@{
            Title    = $t
            PGC      = $null
            Duration = [TimeSpan]::FromSeconds($sec)
            Seconds  = $sec
        }
    }
}

if (-not ($results | Where-Object { $_.Seconds -gt 3600 })) {
    $results += foreach ($t in $validTitles) {
        foreach ($p in 1..6) {
            $out = & $ffmpeg -hide_banner -f dvdvideo -title $t -pgc $p -i $isoFile 2>&1 | Out-String
            if ($out -match 'not found|Invalid') { break }
            if ($out -match 'Duration:\s*(\d+):(\d+):(\d+(?:\.\d+)?)') {
                $sec = ([int]$Matches[1] * 3600) + ([int]$Matches[2] * 60) + [double]$Matches[3]
                [PSCustomObject]@{
                    Title    = $t
                    PGC      = $p
                    Duration = [TimeSpan]::FromSeconds($sec)
                    Seconds  = $sec
                }
            }
        }
    }
}

$results | Sort-Object Seconds -Descending | Select-Object -First 10
```

Extract the title (change -title to the longest one from prior output)
```ps
$outFile = "E:\temp\dvd.mkv"

& $ffmpeg -f dvdvideo -title 1 -analyzeduration 100M -probesize 100M -i $isoFile -map "0:v:0" -map "0:a:m:language:eng" -map "0:s:m:language:eng" -vf "bwdif=mode=0" -c:v libx265 -crf 20 -preset medium -c:a aac -b:a 192k -c:s copy $outFile
```


## Optimize the Output mkv with ffmpeg
(Typically with bluray)
1080p, filtering to only English audio tracks (this should include commentaries)
```ps
$inFile = "E:\temp\The Many Adventures Of Winnie The Pooh Special Edition_t00.mkv"
$outFile = "E:\temp\output.mkv"
$ffmpeg = "F:\GoogleDrive\Tony\Portable\Standalone\ffmpeg-2026-11-11-git-23c4540053-full_build\bin\ffmpeg.exe"

& $ffmpeg -analyzeduration 100M -probesize 100M -i $inFile -map "0:v:0" -map "0:a:m:language:eng" -map "0:s:m:language:eng" -c:v libx265 -crf 22 -preset medium -c:a aac -b:a 192k -c:s copy $outFile
```

4k UHD Source, downscaling to Pixel 9
```ps
$inFile = "E:\temp\your_4k_movie.mkv"
$outFile = "E:\temp\output_4k.mkv"
$ffmpeg = "F:\GoogleDrive\Tony\Portable\Standalone\ffmpeg-2026-11-11-git-23c4540053-full_build\bin\ffmpeg.exe"

& $ffmpeg -analyzeduration 100M -probesize 100M -i $inFile -map "0:v:0" -map "0:a:m:language:eng" -map "0:s:m:language:eng" -vf "scale=2424:-2" -c:v libx265 -pix_fmt yuv420p10le -crf 22 -preset medium -c:a aac -b:a 192k -c:s copy $outFile
```

# Target DVD Directly
- To target dvd directly, first copy MakeMKV's ```libmmbd64.dll``` into ffmpeg's \bin\ folder as ```libdvdcss-2.dll```
- Then use the same commands above, but make $isoFile be the drive (like "h:\")