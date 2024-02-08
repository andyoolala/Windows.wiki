-- top_size_subfolder.ps1
#Parameters
$path = "G:\2.Database"
#$outputFile ="C:\Temp\FolderSize.csv"
 
#Get all Folders, Sub-Folders recursively
$folders = Get-ChildItem -Path $Path -Directory -Recurse
 
#Loop through each folder to Find the size
$FolderSizes = foreach ($folder in $folders) {
    $size = (Get-ChildItem -Path $folder.FullName -File -Recurse | Measure-Object -Property Length -Sum).Sum
    $sizeInMB = $size / 1MB
 
    #Collect Data
    [PSCustomObject]@{
        FolderName = $folder.FullName
        SizeInMB = [Math]::Round($sizeInMB,2)
    }
}
#Export the Result to CSV
$FolderSizes | Format-table
$FolderSizes | Export-Csv -Path $outputFile -NoTypeInformation


#Read more: https://www.sharepointdiary.com/2021/07/get-folder-size-in-powershell.html#ixzz8Pu8sXLcL