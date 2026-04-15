# python-term-2-notesfile_path=r"\\Pine-dc1\ncv3$\142303229\Desktop\School.txt"

#display what is in the file
with open(file_path,"r")as my_file:
    print(my_file.read())
    
    
# add extra data to the file
with open(file_path,"a") as my_file:
    for i in range (2):
        student=input("add a name :")
        my_file writer.writer(f"\n{student}\n")
        
        
# display what is in the file after adding data

with open (file_path,"r" as my_file:
           print(my_file .read())
