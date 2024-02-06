Welcome to the Image-Segmentation-with-Color wiki!
# This work represents the simple segmentation of Image using color filteration

      # Load an image
      image_path = 'Woman_at_Beach.png' #Place the photo in the root directory for simplicity
      image = cv2.imread(image_path)

      # Convert the image to HSV color space
      hsv_image = cv2.cvtColor(image, cv2.COLOR_BGR2HSV)

      # Define the lower and upper bounds for the color you want to segment (e.g., red dress)
      lower_bound = np.array([0, 15, 100], dtype=np.uint8)
      upper_bound = np.array([20, 255, 255], dtype=np.uint8)

      # Create a binary mask based on the color range
      mask = cv2.inRange(hsv_image, lower_bound, upper_bound)

      # Find contours in the binary mask
      contours, _ = cv2.findContours(mask, cv2.RETR_EXTERNAL, cv2.CHAIN_APPROX_SIMPLE)

      # Create a blank image to draw contours
      contour_image = np.zeros_like(image)

      # Draw contours in black and white on the blank image
      cv2.drawContours(contour_image, contours, -1, (255), thickness=cv2.FILLED)


      # Create a blank image to paste the objects inside contours
      output_image = np.zeros_like(image)

      # Extract and paste each object based on the contours
      for i, contour in enumerate(contours):
           # Create a mask for the current contour
           mask_contour = np.zeros_like(mask)
           cv2.drawContours(mask_contour, [contour], -1, 255, thickness=cv2.FILLED)
    
           # Extract the object using the mask
           object_extracted = cv2.bitwise_and(image, image, mask=mask_contour)
    
           # Paste the object into the output image
           output_image = cv2.add(output_image, object_extracted)

      # Display the results.  
      cv2.imshow('Contours', contour_image)
      cv2.imshow('Objects Pasted Inside Contours', output_image)

      cv2.waitKey(0)
      cv2.destroyAllWindows()


<img width="1012" alt="Screen Shot 2024-02-06 at 12 20 17 PM" src="https://github.com/mousavibehnam85/Image-Segmentation-with-Color/assets/154640858/f66c0676-cd5e-4bf4-a376-d9fd632cf881">
