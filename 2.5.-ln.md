# ln

### link
Deleting hard links delete the file if its the last link. 

Soft links never delete the file.

#### Soft Link

    ln -s source_file destination_link

#### Hard Link
    ln file Link_file